A subcomponent can represent an entity in your application, in which you want to scope your services. For example, you might have user sessions in a web application, or entities in a video game. Our goal is to **anchor** services onto subcomponents.

First, you need to create a blade based on your anchor (provide a unique string key for it):
```java
@Blade("Group")
public interface GroupBlade {
    // define your contract
}

@Blade("User")
public interface UserBlade {
    // define your contract
}
```
Finally, you need to define a seed that identifies the blade:
```java
@Seed("Group")
public class GroupId extends UUID {}

@Seed("User")
public record UserData(@Id UUID userId, String username) {}
```

This part is optional, but highly recommended. Define final static constants to pass to the annotations. This will allow you to easily rename Blade keys across your app, as well as to enforce the correct value.
```java
public class Anchor {
    public final static String ITEM = "Item";
}

@Blade(Anchor.ITEM)
public interface ItemBlade {
    // define your contract
}
```