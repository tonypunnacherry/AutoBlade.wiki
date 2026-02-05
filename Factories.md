A factory allows you to construct an implementation with runtime parameters while still being able to inject services into them.

```java
@AutoFactory
public class MyServiceImpl implements MyService {
    @AssistedInject
    public PlayerBadgeImpl(@Assisted String param1, MyOtherService otherService) {
        // todo
    }
}
```

It integrates with Dagger's Assisted Inject functionality. Auto Factory will make the Assisted Factory for you, by using the interface name `MyService` followed by the default suffix `Factory` to create `MyServiceFactory`.

You can use your own custom names by passing either parameter to the `@AutoFactory` annotation:
- suffix: attachment to your interface name
- named: fully override the name of the factory interface