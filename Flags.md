Feature flags lets you "decide" whether you want to bind a service or not, thus making it optional. 

To any optional service, you can use the following:

```java
@Flag(FlagType.FLAG)
public class MyOptionalService implements MyService {
}
```

AutoBlade will mount features based on the flags that you set in the Blade. The flags can be passed as part of the seed, or hydrated from an external source - but you must determine the flags before instantiating your Blade.