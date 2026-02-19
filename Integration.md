AutoBlade is an extension of Dagger. It does not provide all the features you might get from a Dagger module.

```java
public @interface Blade {
    String value() default "App";
    Class<?>[] modules() default {};
}
```

The Blade annotation allows you to pass an array/list of module classes. We will process it and add it to the subcomponent. This allows you to further customize your dependency injection using Dagger's native features. Use Blade to automate the rest. 

This also opens the door to legacy migration from a former Dagger only project. We are constantly adding features, and you can choose to migrate to Blade as needed.

If your legacy modules have parameters, you cannot use `AutoAppBlade.create()` - you must use the Dagger generated app component which would be named `DaggerAppBlade_Auto`. The builder is accessible for you to use when inserting your legacy modules.
