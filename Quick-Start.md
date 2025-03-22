In this *"Hello World"* example we will create a set of services to use a correct greeting for the specified person.

More information can be found in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Contract

First we will create *PersonFlow* contract. Contract is basically an extension point  
(it should be annotated by *@ContractRef*). Please also check annotation *@KeyRef*,  
which specifies the parameter and the key, which will be used to find the assigned case.

```
@ContractRef
public interface PersonFlow {
    public void greeting(@KeyRef("person.name") String name);
}
```

# Case

Then we will create *PersonCase*. The case is persistent entity. In addition to standard parameters it can contain  
keys and services. Keys are used to identify the case (annotation *@KeyRef*). Services specify, which implementation  
of the contract is used by the case (annotation *@ServiceRef*).

*PersonCase* will have following attributes:
- *caseId*: &nbsp;&nbsp;internal id of the case
- *name*: &nbsp;&nbsp;name of the person
- *flow*: &nbsp;&nbsp;the service assigned to the case

```
@AllArgsConstructor
@Getter
@Setter
@ToString
public class PersonCase {
    @IdRef
    private Long caseId;

    @KeyRef("person.name")
    private String name;

    @ServiceRef(PersonFlow.class)
    private Class<? extends PersonFlow> flow;
}
```

# Service

Then we will create two services, which implement *PersonFlow* contract. These services  
should be annotated by *@ImplementationRef* and they will be excluded from autowiring.

```
@Slf4j
@ImplementationRef
public class EmperorFlow implements PersonFlow {
    @Override
    public void greeting(String name) {
        log.info("Ave " + name + " !");
    }
}

@Slf4j
@ImplementationRef
public class KingFlow implements PersonFlow {
    @Override
    public void greeting(String name) {
        log.info("Your Majesty !");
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

In the application we will create two *personCases* with proper flows and then we will send them a greeting  
by using their name. The application will automatically find the related case and based on the *case*,  
it will use the proper implementation.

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

    @Autowired
    private ConfigurableApplicationContext applicationContext;

    @Autowired
    private UseCaseManager useCaseManager;

    @Autowired
    private PersonFlow personFlow;

    @Bean
    public CommandLineRunner commandLineRunner() {
        return args -> {
            PersonCase caesar = useCaseManager.saveUseCase(new PersonCase(null, "Caesar", EmperorFlow.class));
            PersonCase charles = useCaseManager.saveUseCase(new PersonCase(null, "Charles IV", KingFlow.class));
            //
            personFlow.greeting("Caesar");
            personFlow.greeting("Charles IV");
            //
            useCaseManager.deleteUseCase(caesar);
            useCaseManager.deleteUseCase(charles);
            //
            applicationContext.close();
        };
    }
}
```
