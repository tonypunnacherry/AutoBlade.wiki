## Before reading...

Develop an understanding of dependency injection and gain experience with related frameworks in Java, such as Dagger or Guice.

## Blades

Every AutoBlade project is composed of _Blades_, which represent an entity in your application.

Your project must have a `@Root` blade, which represents the app level dependency injection graph. Then, you create blades for any subcomponents/entities that make up your app.

To define a root-level blade, you can use the following interface syntax:
```java
@Root
public interface App {
    AppService service();
}
```