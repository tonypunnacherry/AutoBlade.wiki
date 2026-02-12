Feature flags lets you "decide" whether you want to bind a service or not, thus making it optional. 

To any optional service, you can use the following:

```java
@Optional
@Flag(FlagType.FLAG)
public class MyOptionalService implements MyService {
}
```

AutoBlade will mount features based on the flags that you set in the Blade. Flags must be passed as a set when building your Blade. You can allow dynamic flags, which lets you toggle / update the data in advance. If no flags are passed, it will be treated as "true" by default (meaning the feature won't be excluded).

You can also use these flags to "inject" configuration data (see next page, Rules) related to the flag.