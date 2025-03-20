In this example we will create a simple service, which will send
personalized greeting to the specified person.

# Contract

First we will create *PersonFlow* contract (interface):
```
@ContractRef
public interface PersonFlow {
    public void greeting(@KeyRef("person.name") String name);
}
```

