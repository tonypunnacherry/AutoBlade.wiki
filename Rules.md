Rules are a method to attach information to a feature flag. You may have a specific configuration or default value which you'd like to import into your features.

Rules let you specify a contract, and fulfill the contract at various scopes of your application. The app selects the "preferred" rule candidate based on your selection, and automatically injects it into your service.

For example, you might have an investment account and you need an initial balance. You can set a rule to have a default balance of $1000 for all investment accounts. But upon instantiation of your investment account, you select an investment account type. Some investment account types may have a rule that overrides your default $1000. Then maybe your user might want to personalize that further with their own custom value.

Rules allow you to capture the final outcome based on multiple of these conflicting scenarios. The highest order entity that "votes" will have the final say in the rule which gets propagated down to the entity that owns the feature. But a feature flag can be owned by multiple entities.

You can always inject your rule set into any service. However, see the hydration page to take advantage of even more powerful ways to inject rule data directly into your application.