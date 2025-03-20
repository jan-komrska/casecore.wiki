In this example we will create a set of services, which will send
a personalized greeting to the specified person.

You can aslo check sources in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Contract

First we will create *PersonFlow* contract. Contract is basically an extension point  
(it should be annotated by *@ContractRef*). Please also check annotation *@KeyRef*.  
It specifies, which parameter and which key will be used by *casecore* library  
to find the assigned case.

```
@ContractRef
public interface PersonFlow {
    public void greeting(@KeyRef("person.name") String name);
}
```

# Service

Then we will create two services, which implements *PersonFlow* contract.  
These services are managed by *casecore* library and the should be is excluded  
from autowiring. These services should be annotated by *@ImplementationRef*.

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

# Case

After that we will create *PersonCase*. The case is persistent entity, which is managed  
by *casecore* library. The case contains:
- parameters
- keys (the key is used to identify the case)
- services (the service is implemented contract)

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
    private Class<? extends PersonFlow> service;
}
```

# Application

Finally we will implement *spring-boot* application.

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
            PersonCase charlemagne = useCaseManager.saveUseCase(new PersonCase(null, "Charlemagne", KingFlow.class));
            //
            personFlow.greeting("Caesar");
            personFlow.greeting("Charlemagne");
            //
            useCaseManager.deleteUseCase(caesar);
            useCaseManager.deleteUseCase(charlemagne);
            //
            applicationContext.close();
        };
    }
}
```
