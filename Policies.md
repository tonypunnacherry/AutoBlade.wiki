Define your context - this is what helps "decide" the rules
```java
public enum Plan { FREE, PRO, ENTERPRISE }
public enum Role { ADMIN, EDITOR, VIEWER }
```

Define what data your features need from your policies as a record.
```java
@Policy
public record AnalyticsRules(int retentionDays, boolean canExport) {}
```

Inject your rule into service - a flag is required to map the rule to the service dynamically
```java
@Flag(Feature.ANALYTICS)
@Scoped
@Anchored(Anchor.PROJECT)
public class AnalyticsService {
    private final AnalyticsRules rules;

    @Inject
    public AnalyticsService(@Rule AnalyticsRules rules) {
        this.rules = rules;
    }
}
```
You can also inject `@Rule Provider<AnalyticsRules> liveRules` if you'd like to fetch the "latest" version of rules. This is only needed if you're using a non-final rule set.

Route your rules to each "layer" (decision making step):
```java
public class ProAdminRules {
    @Rule(Feature.ANALYTICS)
    public FeaturePolicy<AnalyticsRules> analytics() {
        // Simple, clean, and 100% serializable
        return FeaturePolicy.enabled(new AnalyticsRules(365, true));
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
    @Id UUID userId, 
    @Discriminator Role role, // This is the "Key" for the rules
    String username
) {}
```

Think of this like a "CSS" for your app rules. We will be refining the design.