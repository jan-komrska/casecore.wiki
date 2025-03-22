In this example we will create a simple build process with retry management.

More information can be found in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Scenario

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
- *closed*: &nbsp;&nbsp;information, if case was closed
- *projectId*: &nbsp;&nbsp;id of project, which should be build
- *flow*: &nbsp;&nbsp;the service assigned to the case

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
