A strategy allows you to return an implementation for an interface using a dynamic key. For example, you may have multiple "payment strategies" with a shared interface. However, you won't know which payment strategy to use until the user decides.

Here is an example.
```java
public interface Food {
    void eat();
    void cook();
}
```

You can define an enum to act as a "key" for each action type:
```java
public enum FoodType {
    CUPCAKE,
    PIZZA,
    BANANA
}
```

Next, you can create a "key" that binds your strategy using our `@Strategy` annotation:
```java
@Strategy
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE)
public @interface FoodStrategy {
    FoodType value();
}
```

Finally, you can bind your implementation to a strategy key:
```java
@FoodStrategy(FoodType.PIZZA)
@Scoped
@Anchored(Anchor.USER)
public class Pizza implements Food {
    private final UserData data;
    private final Messaging messaging;

    private boolean cooked;
    private boolean consumed;

    @Inject
    public Pizza(Messaging messaging, UserData data) {
        this.data = data;
        this.messaging = messaging;
        this.cooked = false;
        this.consumed = false;
    }

    @Override
    public void cook() {
        if (data.role != Role.CHEF) {
            this.messaging.send("You must be a chef to cook!");
            return;
        }
        this.messaging.send("Pizza is cooked!");
    }

    @Override
    public void eat() {
        if (!this.cooked) {
            this.messaging.send("Pizza must be cooked before consumption!");
            return;
        }
        this.messaging.send("Pizza is consumed!");
    }
}
```
You can change eating/cooking rules based on each food type. A banana wouldn't need to be cooked, so you can respond accordingly.

You can also use any anchor with your strategies, but you must use the same one for every strategy. You can use transient/singleton/scoped lifetimes for each strategy, and while we allow mixing them up, we recommend using a consistent lifetime for all your strategies. 

Finally, you can use auto builder/factory with strategies to help pass any shared assisted arguments, but we will require consistent usage of them across all your strategies as we will need to generate a shared interface to store in the internal strategy map. AutoBlade will automatically handle this, so you just need to tag each strategy implementation with `@AutoFactory` and `@AutoBuilder`, as well as your assisted inject / parameters. We require you to do this for all implementations, as it increases clarity in your code.