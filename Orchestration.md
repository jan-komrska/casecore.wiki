In this example we will create a simple process to review the document.  
The process will orchestrate two micro-services (*UploadService* and *ReviewService*).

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

# UploadService (Mock)
First we will create *UploadService* together with *UploadServiceCallback*.

*UploadService* will be standard *spring-boot* service, which will accept the request  
and after some delay it will invoke the callback.

*UploadServiceCallback* will be contract (annotated by *@ContractRef*). It will dispatch  
any incoming request to the proper case based on *pageUrl* (see annotation *@KeyRef*).

```
@ContractRef
public interface UploadServiceCallback {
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

# ReviewService (Mock)
Then we will create *ReviewService* together with *ReviewServiceCallback*.  
The design will be similar to *UploadService(Callback).*

```
@ContractRef
public interface ReviewServiceCallback {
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

# Contract

First we will create *DocumentFlow* contract (it should be annotated by *@ContractRef*).  
The contract will extend *UploadServiceCallback* and *ReviewServiceCallback* contracts.

```
@ContractRef(primary = false)
public interface DocumentFlow extends UploadServiceCallback, ReviewServiceCallback {
    public void run(@IdRef Long caseId);
}
```

# Case

Then we will create *DocumentCase* with following attributes:
- *caseId*: &nbsp;&nbsp;internal id of the case
- *closed*: &nbsp;&nbsp;information, if case was closed
- *documentId*: &nbsp;&nbsp;id of document, which should be reviewed
- *pageUrl*: &nbsp;&nbsp;URL of published document
- *flow*: &nbsp;&nbsp;the service assigned to the case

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
