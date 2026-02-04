## Injection

Now, you need to inject services into your Blade. To do this, you can make a class for your service with either the `@Transient` or `@Singleton` annotation. Unlike Dagger and Guice frameworks, you must include a valid interface with your implementation. Self-binding is not allowed.
```java
@Singleton
public class AppServiceImpl implements AppService {
    @Inject
    public AppServiceImpl() {}

    public void hello() {
        System.out.println("hello");
    }
}
```
Transient services return a new instance each time you request it, while singleton services maintain the same instance for the lifetime of your Blade. Unlike traditional DI frameworks, you don't need a module. AutoBlade will automatically manage modules and components for you.