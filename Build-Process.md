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
Annotation *@MethodRef* specifies that the method should be executed asynchronously  
and that it should be stored in the database, so it can be retries in case of failure.
Annotation *@IdRef* specifies, that we will use internal id to find the case.  
*ActionContext* parameter contain information about the action:
- how many times it was already executed
- the information about the last exception
- the flag, if the action should be retried in case of problems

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
