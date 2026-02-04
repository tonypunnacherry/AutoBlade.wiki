A subcomponent can represent an entity in your application, in which you want to scope your services. For example, you might have user sessions in a web application, or entities in a video game. Our goal is to **anchor** services onto subcomponents.

To define anchors, you need to perform three steps. First, you need to define a "blade type" enum that implements our type interface:
```java
public enum Anchors implements BladeType {
   GROUP,
   USER
}
```
Second, you need to create blades based on your anchor:
```java
@Blade(Anchors.GROUP)
public interface GroupBlade {
    // define your contract
}

@Blade(Anchors.USER)
public interface GroupBlade {
    // define your contract
}
```
Finally, you need to define a seed that identifies the blade:
```java
@Seed(Anchors.GROUP)
public class GroupId extends UUID {}

@Seed(Anchors.USER)
public record UserData(@Id UUID userId, String username) {}
```