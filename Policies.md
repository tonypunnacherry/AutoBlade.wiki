Define your context - this is what helps "decide" the rules
```java
public enum Plan { FREE, PRO, ENTERPRISE }
public enum Role { ADMIN, EDITOR, VIEWER }
```

Define what data your features need from your policies. It must be an interface, NOT a record.
```java
@Policy
public interface AnalyticsRules {
    default int retentionDays() { return 30; } 
    default boolean canExport() { return false; }
}
```

Inject your rule into service - a flag is required to map the rule to the service dynamically
```java
@Flag(Feature.ANALYTICS)
@Anchored(Anchor.PROJECT)
public class AnalyticsService {
    private final AnalyticsRules rules;

    @Inject
    public AnalyticsService(@Rule AnalyticsRules rules) {
        this.rules = rules;
    }
}
```

Route your rules to each "layer" (decision making step):
```java
@RuleSet(layer = Layer.PLAN_DEFAULTS)
public class ProAdminRules {
    @Rule(Feature.ANALYTICS)
    public FeaturePolicy<AnalyticsRules> analytics() {
        return FeaturePolicy.enabled(new AnalyticsRules() {
            @Override public int retentionDays() { return 365; }
        });
    }
}
```

Register your policies:
```java
@RuleSet(layer = Layer.PLAN_DEFAULTS)
public class ProPlanManifest extends RuleRouter<Plan> {
    @Override
    public void configure(RuleBinder<Plan> binder) {
        // Nested Routing: If they are ALSO an ADMIN
        binder.route(Plan.PRO)
              .nested(Role.class)
              .route(Role.ADMIN, ProAdminRules.class)
              .route(Role.EDITOR, ProEditorRules.class);
    }
}
```

Update your seed so it keeps track of the value to "discriminate" against in your seed:

```java
@Seed("User")
public record UserData(
    UUID userId, 
    @Discriminator Role role, // This is the "Key" for the rules
    String username
) {}
```