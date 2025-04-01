In this example we will describe, how to implement a simple process to review the document.  
The process will orchestrate two services (*UploadService* and *ReviewService*) with help of callbacks.

More information can be found in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Scenario

![Review Document Use-Case](images/review-document-usecase.png)

Trigger:
- the client will start *ReviewDocumentFlow*

Main flow:
- the *flow* will generate temporary *pageUrl*
- the *flow* will send request to upload the document to *pageUrl* to *UploadService*
- once *UploadService* will publish the page,  
  it will notify the *flow* using the callback (*pageUploaded*)
- then the *flow* will send request to review the published document to *ReviewService*
- once *ReviewServic*e will collect feedback from reviewers,  
  it will notify the *flow* using the callback (*pageReviewed*)
- finally the *flow* is finished and it can be closed

# Design

Now we can start to implement a process with help of *spring-boot* and *casecore* library.

## UploadService (Mock)
First we will create *UploadService* together with *UploadServiceCallback*.

*UploadService* will be standard *spring-boot* service, which will accept the request  
and after some delay it will invoke the callback.

*UploadServiceCallback* will be an interface annotated by *@ContractRef* with method *pageUploaded*.  
The library will create an extension point from it. This extension point will be injected into  
*UploadService* and used to dispatch the callback to the proper case based on *@KeyRef* parameter  
(in our case *pageUrl*). Additionally we can also use annotation *@MethodRef* to specify,  
if the method should be asynchronous (with a specific task executor) or persistent.

```
@ContractRef
public interface UploadServiceCallback {
    @MethodRef(async = false, persistent = false)
    default public void pageUploaded(@KeyRef String pageUrl, int pageState, String message) {
        throw new UnsupportedOperationException();
    }
}

@Slf4j
@Service
public class UploadService {
    @Autowired
    private UploadServiceCallback callback;

    @Async
    public void uploadPage(String pageUrl, String pageContent) {
        log.info("upload of page {} started", pageUrl);
        try {
            Thread.sleep(2000);
        } catch (InterruptedException ex) {
            // DO NOTHING
        }
        log.info("upload of page {} finished", pageUrl);
        //
        callback.pageUploaded(pageUrl, 0, "OK");
    }
}
```

## ReviewService (Mock)
Then we will create *ReviewService* together with *ReviewServiceCallback*.  
The design will be similar to *UploadService(Callback).*

```
@ContractRef
public interface ReviewServiceCallback {
    @MethodRef(async = false, persistent = false)
    default public void pageReviewed(@KeyRef String pageUrl, int score, String message) {
        throw new UnsupportedOperationException();
    }
}

@Slf4j
@Service
public class ReviewService {
    @Autowired
    private ReviewServiceCallback callback;

    @Async
    public void reviewPage(@KeyRef String pageUrl) {
        log.info("review of page {} started", pageUrl);
        try {
            Thread.sleep(2000);
        } catch (InterruptedException ex) {
            // DO NOTHING
        }
        log.info("review of page {} finished", pageUrl);
        //
        callback.pageReviewed(pageUrl, 10, "Great page!");
    }
}
```

## Contract

After that we can create *DocumentFlow* contract (annotated by *@ContractRef*). The contract will extend  
*UploadServiceCallback* and *ReviewServiceCallback* contracts. Additionally it will specify method *run*  
with parameter *caseId*, which will be used to find the case (annotation *@IdRef*). Again it is possible  
to use annotation *@MethodRef* to make the method asynchronous or persistent.

```
@ContractRef(primary = false)
public interface DocumentFlow extends UploadServiceCallback, ReviewServiceCallback {
    @MethodRef(async = false, persistent = false)
    public void run(@IdRef Long caseId);
}
```

## Case

Then we will create *DocumentCase* with following attributes:
- *caseId*: &nbsp;&nbsp;internal id of the case
- *closed*: &nbsp;&nbsp;information, if case was closed
- *documentId*: &nbsp;&nbsp;id of document, which should be reviewed
- *pageUrl*: &nbsp;&nbsp;URL of published document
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
public class DocumentCase {
    @IdRef
    private Long caseId;

    @ClosedRef
    private boolean closed;

    private Long documentId;

    @KeyRef
    private String pageUrl;

    @ServiceRef(DocumentFlow.class)
    private Class<? extends DocumentFlow> flow;
}
```

## Service

Then we will create *ReviewDocumentFlow* service, which implements *DocumentFlow* contract.  
The service (annotated by *@ImplementationRef*) should implement our scenario:
- method *run*  
  it will obtain *documentCase* using *useCaseManager*  
  it will generate *pageUrl*, which will be used as alternate key  
  it will invoke *uploadService*  
  
- method *pageUploaded*  
  it will obtain *documentCase* using *useCaseManager*  
  it will invoke *reviewService*  
  
- method *pageReviewed*  
  it will obtain *documentCase* using *useCaseManager*  
  it will close the case

```
@Slf4j
@ImplementationRef
public class ReviewDocumentFlow implements DocumentFlow, UploadServiceCallback {
    @Autowired
    private UseCaseManager useCaseManager;

    @Autowired
    private UploadService uploadService;

    @Autowired
    private ReviewService reviewService;

    @Override
    public void run(Long caseId) {
        DocumentCase documentCase = useCaseManager.getUseCase(caseId, DocumentCase.class);
        log.info("started case [caseId={}]", documentCase.getCaseId());
        useCaseManager.saveUseCase(documentCase);
        //
        documentCase.setPageUrl("page-" + UUID.randomUUID().toString());
        useCaseManager.saveUseCase(documentCase);
        //
        log.info("sending internal-publish request [documentId={}, pageUrl={}]", //
                documentCase.getDocumentId(), documentCase.getPageUrl());
        uploadService.uploadPage(documentCase.getPageUrl(), "...");
    }

    @Override
    public void pageUploaded(@IdRef String pageUrlAsCaseId, int pageState, String message) {
        DocumentCase documentCase = useCaseManager.getUseCase(pageUrlAsCaseId, DocumentCase.class);
        log.info("received internal-publish response [documentId={}, pageUrl={}, pageState={}]", //
                documentCase.getDocumentId(), documentCase.getPageUrl(), pageState);
        //
        log.info("sending internal-review request [documentId={}, pageUrl={}]", //
                documentCase.getDocumentId(), documentCase.getPageUrl());
        reviewService.reviewPage(documentCase.getPageUrl());
    }

    @Override
    public void pageReviewed(@IdRef String pageUrlAsCaseId, int score, String message) {
        DocumentCase documentCase = useCaseManager.getUseCase(pageUrlAsCaseId, DocumentCase.class);
        log.info("received internal-review response [documentId={}, pageUrl={}, score={}]", //
                documentCase.getDocumentId(), documentCase.getPageUrl(), score);
        //
        documentCase.setClosed(true);
        useCaseManager.saveUseCase(documentCase);
        //
        log.info("finished case [caseId={}]", documentCase.getCaseId());
    }
}
```

## Configuration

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

## Application

And finally we will create *spring-boot* application. The application should *@Import(CoreCaseConfiguration.class)*  
and it should specify, which packages should be scanned by *@CaseCoreScan("org.minutetask.tstapp")*.


In the application we will create *documentCase* and we will set its flow to *ReviewDocumentFlow*. Then we will  
store *documentCase* in the database using *useCaseManager* and finally we will run *documentFlow*.

```
@Slf4j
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
    private DocumentFlow documentFlow;

    @Bean
    public CommandLineRunner commandLineRunner() {
        return args -> {
            DocumentCase reviewCase = new DocumentCase();
            reviewCase.setDocumentId(1002l);
            reviewCase.setFlow(ReviewDocumentFlow.class);
            reviewCase = useCaseManager.saveUseCase(reviewCase);
            log.info("document case: {}", reviewCase.toString());
            //
            documentFlow.run(reviewCase.getCaseId());
            //
            Thread.sleep(10000);
            applicationContext.close();
        };
    }
}
```
