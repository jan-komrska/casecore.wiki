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
