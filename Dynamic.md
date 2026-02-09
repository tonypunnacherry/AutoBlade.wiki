Dynamic binding lets you "decide" whether you want to bind a service or not, thus making it optional. 

To any optional service, you can use the following:

```java
@Optional
public class MyOptionalService implements MyService {
    @Decide
    public static boolean decide(...) {
        // Make your decision based on your model
    }
}
```

You can decide based on any injectable service. However, AutoBlade will throw an error if it is impossible to fulfill this. This allows compatibility with hydration, where you can efficiently hydrate your app configuration or user settings quickly.

You can also make your decision "permanent" to your blade. This means you cannot change the decision after the Blade is mounted, even if your service is transient.