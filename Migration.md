## Migrating to Blades

If you need to incrementally migrate from Dagger, you can use the `legacy` parameter in the `@Blade` annotation. Blade will set up the legacy modules for you.

If your legacy modules have parameters, you cannot use `AutoAppBlade.create()` - you must use the Dagger generated app component which would be named `DaggerAppBlade_Auto`. The builder is accessible for you to use when inserting your legacy modules.

If you have subcomponents that are still written with Dagger, you can add their builder to the app blade contract. 