In this example we will create a simple build process with retry management.

More information can be found in [test-application](https://github.com/jan-komrska/casecore/blob/master/test-application/src/main/java/org/minutetask/tstapp/Application.java).

# Scenario

Trigger:
- the client will start the build

Main flow:
- the build will execute compilation of project classes
- the build will package the compiled code into distributable format
- the build will copy the package into the shared repository
