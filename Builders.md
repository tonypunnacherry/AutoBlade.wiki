A builder (like a factory) allows you to construct an implementation with runtime parameters while still being able to inject services into them. The key difference is that it follows the builder pattern to pass arguments.

```java
@AutoBuilder
public class MyServiceImpl implements MyService {
    @AssistedInject
    public PlayerBadgeImpl(@Assisted String param1, MyOtherService otherService) {
        // todo
    }
}
```

Usage:
```java
myServiceBuilder.setParam1("test").build();
```

It integrates with Dagger's Assisted Inject functionality. Auto Builder will make the Assisted Factory for you, by using the interface name `MyService` followed by the default suffix `Factory` to create `MyServiceBuilder`.

You can use your own custom names by passing either parameter to the `@AutoBuilder` annotation:
- suffix: attachment to your interface name
- named: fully override the name of the factory interface