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
```java
For[Anchor]<S>
ForEach[Anchor]<F, S>
Exists[Anchor]<F>
All[Anchor]s<F>
Count[Anchor]s<F>
Select[Anchor]s<F, R>
```

You can also use predicates to "guard" an optional service. Just add `@Guard(YourFilterName.class)` to the service. This will bind your service as optional, and only return it if the predicate is satisfied. This is different from validation, which evaluates assisted parameters and throws an error if validation fails (see next page). 

## Optional

Filters allow you to make services optional. Thus, you can use the following predicates as needed:
```java
Optional<F, S>
OptionalFor[Anchor]<F, S>
```

If the filter fails, the service will not execute, assuming you use `ifPresent` with the returned Optional wrapper.

Furthermore, you can also pre-compute optional services. Mark `@Optional(PreFilter.class)` on the service. This will create a pre-calculated filter on the service for the lifetime of your entity, in comparison to the dynamic filter used above. In the Blade Govern section, see the Flags and Rules section for a better way to handle rule-based disabling of a feature.