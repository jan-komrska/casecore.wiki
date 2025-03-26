In this example we will create a simple build process with retry management.

More information can be found in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Scenario

![Build Project Flow](images/build-project-flow.png)

Trigger:
- the client will start the project build

Main flow:
- the build will compile project source code
- the build will package the compiled code into distributable format
- the build will copy the package into the shared repository

# Contract

First we will create *BuildFlow* contract (it should be annotated by *@ContractRef*).

Annotation *@MethodRef* specifies that the method should be asynchronous and persistent,  
so it can be retried in case of failure.

Annotation *@IdRef* specifies, that internal id will be used to find the case.

*ActionContext* provides information about the state of the action:
- how many times the action was already executed
- what was the last exception during processing of the action
- the flag, if the action should be retried in case of the exception

```
@ContractRef(primary = false)
public interface BuildFlow {
    @MethodRef(async = true, persistent = true)
    public void run(@IdRef Long caseId, ActionContext actionContext);

    @MethodRef(async = true, persistent = true)
    public void compileProject(@IdRef Long caseId, ActionContext actionContext);

    @MethodRef(async = true, persistent = true)
    public void packageProject(@IdRef Long caseId, ActionContext actionContext);

    @MethodRef(async = true, persistent = true)
    public void deployProject(@IdRef Long caseId, ActionContext actionContext);
}
```

# Case

Then we will create *BuildCase* with following attributes:
- *caseId*: &nbsp;&nbsp;internal id of the case
- *closed*: &nbsp;&nbsp;information, if the case was closed
- *projectId*: &nbsp;&nbsp;id of project, which should be build
- *flow*: &nbsp;&nbsp;the service assigned to the case

The library will store the case in database using *UseCaseEntity* (table *cc_usecase*).  
The system attributes (*caseId*, *closed*) are mapped directly to entity attributes,  
the rest of attributes is serialized as *JSON* in *useCaseEntity.data*.

*CaseCore* schema:

![Use-Case DB Schema](images/casecore-dbschema-1.png)

*BuildCase* source:

```
@Getter
@Setter
@ToString
public class BuildCase {
    @IdRef
    private Long caseId;

    @ClosedRef
    private boolean closed;

    private Long projectId;

    @ServiceRef(BuildFlow.class)
    private Class<? extends BuildFlow> flow;
}
```

# Service

Then we will create *BuildFlowImpl* service (annotated by *@ImplementationRef*), which implements *BuildFlow* contract.  
The service should implement our scenario.

In the beginning of each method we will obtain *buildCase* using *useCaseManager*. Then the method should continue  
with business logic (in our case it will log the message). Finally the method will invoke the next action using *buildFlow*.  
Additionally in methods *packageProject* and *deployProject* we will simulate the exception during the first execution.  
These methods should be automatically retried after time specified by *actionContext.retryOnFailureDelay* (in seconds).

The library will store information about the executed method using *UseCaseActionEntity* (table *cc_usecaseaction*).  
Again system attributes are mapped directly to entity attributes and exposed to the developer using *ActionContext*,  
the rest of attributes is serialized as *JSON* in *useCaseActionEntity.data*.

*CaseCore* schema:

![Use-Case DB Schema](images/casecore-dbschema-2.png)

*BuildFlowImpl* source:

```
@Slf4j
@ImplementationRef
public class BuildFlowImpl implements BuildFlow {
    @Autowired
    private UseCaseManager useCaseManager;

    @Lazy
    @Autowired
    private BuildFlow buildFlow;

    @Override
    public void run(Long caseId, ActionContext actionContext) {
        BuildCase buildCase = useCaseManager.getUseCase(caseId, BuildCase.class);
        log.info("build started [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        //
        log.info("sending compileProject request [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        buildFlow.compileProject(caseId, null);
    }

    @Override
    public void compileProject(Long caseId, ActionContext actionContext) {
        BuildCase buildCase = useCaseManager.getUseCase(caseId, BuildCase.class);
        log.info("compiling project [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        //
        log.info("sending packageProject request [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        buildFlow.packageProject(caseId, null);
    }

    @Override
    public void packageProject(Long caseId, ActionContext actionContext) {
        BuildCase buildCase = useCaseManager.getUseCase(caseId, BuildCase.class);
        log.info("package project [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        //
        if (actionContext.getRetryCount() == 0) {
            actionContext.setRetryOnFailureDelay(10);
            throw new IllegalStateException();
        }
        //
        log.info("sending deployProject request [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        buildFlow.deployProject(caseId, null);
    }

    @Override
    public void deployProject(Long caseId, ActionContext actionContext) {
        BuildCase buildCase = useCaseManager.getUseCase(caseId, BuildCase.class);
        log.info("deploying project [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
        //
        if (actionContext.getRetryCount() == 0) {
            actionContext.setRetryOnFailureDelay(10);
            throw new IllegalStateException();
        }
        //
        buildCase.setClosed(true);
        useCaseManager.saveUseCase(buildCase);
        //
        log.info("build finished [caseId={}, projectId={}]", buildCase.getCaseId(), buildCase.getProjectId());
    }
}
```

# Configuration

In *application.properties* we will setup connection to database and we will also specify,  
that *spring-boot* should automatically create the database schema:

```
# Log Patterns
logging.pattern.console= %d{HH:mm:ss} [%10.10thread][%-5level] %msg%n

# Database Connection
spring.datasource.url=jdbc:mariadb://localhost:3306/corecasedb?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=123456
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

# Database Migration
spring.jpa.generate-ddl=true
```

# Application

And finally we will create *spring-boot* application. The application should *@Import(CoreCaseConfiguration.class)*  
and it should specify, which packages should be scanned by *@CaseCoreScan("org.minutetask.tstapp")*.

In the application we will create *buildCase* and we will set its flow to *BuildFlowImpl*. Then we will store *buildCase*  
to the database using *useCaseManager* and finally then we will run *buildFlow*.

```
@Import(CoreCaseConfiguration.class)
@CaseCoreScan("org.minutetask.tstapp")
@EnableAsync
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    //

    @Lazy
    @Autowired
    private Application self;

    @Autowired
    private ConfigurableApplicationContext applicationContext;

    @Autowired
    private UseCaseManager useCaseManager;

    @Autowired
    private BuildFlow buildFlow;

    @Bean
    public CommandLineRunner commandLineRunner() {
        return args -> {
            BuildCase buildCase = new BuildCase();
            buildCase.setProjectId(2001l);
            buildCase.setFlow(BuildFlowImpl.class);
            buildCase = useCaseManager.saveUseCase(buildCase);
            //
            buildFlow.run(buildCase.getCaseId(), null);
            //
            Thread.sleep(40000);
            applicationContext.close();
        };
    }
}
```
