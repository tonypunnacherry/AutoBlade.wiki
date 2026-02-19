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