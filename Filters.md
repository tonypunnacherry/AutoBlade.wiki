Filters allow you to specify logic that validates your current entity.

```java
@Anchored(Anchor.PLAYER)
public class RewardPolicy implements BladeFilter {
    private final AliveFilter alive;
    private final PlayerData seed;

    @Inject
    public RewardPolicy(AliveFilter alive, PlayerData seed) {
        this.alive = alive;
        this.seed = seed;
    }

    public boolean canReceive() {
        return alive.isOk() && !seed.isBanned();
    }
}
```

Use with predicates:
```java
@Inject ForEach<RewardPolicy, RewardService> rewardedPlayers;

public void run() {
    rewardedPlayers.forEach(RewardService::payout);
}
```

Here are some predicates you can use:
```
For<S>
ForEach<F, S>
Exists<F>
All<F>
Count<F>
Select<F, R>
```

You can also use predicates to "guard" an optional service. Just add `@Guard(YourFilterName.class)` to the service. This will bind your service as optional, and only return it if the predicate is satisfied. This is different from validation, which evaluates assisted parameters and throws an error if validation fails (see next page). 