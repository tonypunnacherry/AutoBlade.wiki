This feature is NOT done. This is just a dump of ideas/proposals.

## Hydration
To LOAD the data from an external "source" into your Blades. This can populate your seed/payload, repositories, as well as your individual snapshot values. Note that the seed acts as your entity's "data model" - so you must hydrate it to regenerate your Blade. After that, AutoBlade can hydrate any services using your hydration manifest, by calling the appropriate setter methods.

Two options: EAGER (hydrate immediately upon the creation of your Blade- otherwise load a new instance of the seed), or LAZY (hydrates only when a service requires access- thus data is pulled via a provider).

- EAGER hydration is done by hydrating your seed. A seed must be eagerly hydrated. Eager hydration is automatic for every seed, if you add a storage policy to it. A seed should not consist of any temporary states that you do not wish to store permanently and identify the entity.
- LAZY hydration is done by hydrating your service. The value will only be hydrated once the service is created, by calling all the "hydrators"

A hydrator is marked with `@Hydrate`. You must apply it to a method, or a field marked with `@Setter`. AutoBlade will implicitly assume the property name based on the method args and the field names. But you can pass a custom property name with `@Hydrate("fieldName")`.

You can attach storage strategies to the seed. Blade will make a "manifest" that maps out the most efficient hydration/flushing strategy. Your strategy will consume the manifest and generate appropriate external calls to your storage provider. We have built-in strategies for common storage mechanisms including SQL, and will constantly work to add more support. You can always extend/customize strategies if you need, or build your own strategy from scratch if there is zero support.

You can also set up caching with every storage policy. There is a cache policy if you'd like to customize it further. There is support for in-memory caches and L2 caches. Note that in-memory caching of your repository structures are already built-in using a (possibly concurrent) hash map, but you can swap out repository caching with your own custom policies too.

You can also hydrate your rules directly, and provide dynamic defaults.

## Flushing

To SAVE the data to your external "source"
Two "stages"--
1. "Hold" - which stages the data in memory for flushing when triggered
2. "Release" - releases the data updates to the external service

Release policy: EAGER or LAZY. Lazy means you only release upon a trigger. You must call the release on your own. EAGER will release as soon as your data model is updated. This is generally not recommended as it can have a significant performance impact. A rare exception may be if you are releasing to another container in memory that exists outside of your AutoBlade app.

By default, release is lazy. You can force "eager" release polices per event (e.g. creation, deletion, updating) in your data policy. However, a deletion event won't trigger with a sudden crash or program shut down. You must lazily trigger your release with your own detection.

```java
@Seed(Anchor.USER)
// The user just lists the tiers. Your library coordinates the sequence.
@StorageTier(provider = RedisCache.class)
public record UserSeed(@Id UUID id) {}
```

## Data Policy

Defining your data policy:

```java
import java.util.Map;
import java.util.Set;

/**
 * Defines how data is moved between the State Machine (Seed) and external storage.
 * @param <S> The specific Seed type this policy governs.
 */
public interface DataPolicy<S extends Seed> {

    /**
     * Executes the read operation.
     * @param seed The identity anchor.
     * @param manifest The compile-time resolved list of required fields.
     * @return A result containing the data and its source.
     */
    HydrationResult hydrate(S seed, HydrationManifest manifest);

    /**
     * Executes the write operation for modified fields only.
     * @param seed The identity anchor.
     * @param changes The delta of changes tracked by the State Machine.
     */
    void flush(S seed, DirtyMap changes);

    /**
     * Defines how long data should live in the State Machine's memory.
     */
    default PersistenceLifecycle getLifecycle() {
        return PersistenceLifecycle.STATELESS_PIPE;
    }

    /**
     * Defines how the system should handle simultaneous updates to the same Seed.
     */
    default ConcurrencyStrategy getConcurrencyStrategy() {
        return ConcurrencyStrategy.OPTIMISTIC;
    }

    // --- Supporting Types ---

    /**
     * The 'Read Mask'.
     * @param requiredFields Fields explicitly requested by the DI services.
     * @param isEager If true, these fields must be loaded before service instantiation.
     */
    record HydrationManifest(Set<String> requiredFields, boolean isEager) {}

    /**
     * The 'Read Result'.
     * @param data Map of field names to values.
     * @param source Metadata about where the data was found (Cache vs Store).
     */
    record HydrationResult(Map<String, Object> data, DataSource source) {}

    /**
     * The 'Write Mask'.
     * Provides a view of what changed, what stayed the same, and what was never loaded.
     */
    interface DirtyMap {
        /** Returns only the fields modified since hydration. */
        Map<String, Object> getDelta();

        /** Returns all fields currently held in memory (Hydrated + Modified). */
        Map<String, Object> getSnapshot();

        /** Returns true if the field was modified during the current interaction. */
        boolean isDirty(String fieldName);

        /** Returns true if the field was loaded (allows distinguishing null from missing). */
        boolean wasHydrated(String fieldName);

        /** The value of the field before it was modified (useful for CAS/Audit). */
        Object getOriginalValue(String fieldName);
    }

    // --- Enums for Architectural Configuration ---

    enum DataSource {
        MEMORY,      // From the Stateful Resident cache
        L2_CACHE,    // From a distributed cache (e.g., Redis)
        PERSISTENT,  // From the primary DB
        SYNTHETIC    // Calculated or default values
    }

    enum PersistenceLifecycle {
        /** Discard state and clear memory after every flush. */
        STATELESS_PIPE, 
        
        /** Keep state in memory across multiple interactions until a timeout or manual eviction. */
        STATEFUL_RESIDENT 
    }

    enum ConcurrencyStrategy {
        /** No locking; last flush wins. */
        NONE,
        /** Compare-and-swap based on a version or timestamp. */
        OPTIMISTIC,
        /** Exclusive lock on the Seed during the entire transition. */
        PESSIMISTIC
    }
}
```

Wrappers to pass custom settings to existing policies.  This would allow you to specify hydration/flushing rules in particular

```java
// User defines a generic SQL driver
DataPolicy<UserSeed> sqlDriver = new MySqlDriver<>();

// User creates a "Stateless" wrapper for their Web API
DataPolicy<UserSeed> webPolicy = new PolicyWrapper<>(sqlDriver, PolicySettings.WEB_API);

// User creates a "Stateful" wrapper for their Game Server using the SAME driver
DataPolicy<UserSeed> gamePolicy = new PolicyWrapper<>(sqlDriver, PolicySettings.GAME_SERVER);
```

## Partial Hydration

Often times, you don't want to fully hydrate your application - maybe because you only need a part of it. AutoBlade supports partial hydration, and will skip instantiating any dependencies that cannot work with your partial build. You would only be able to use what you chose to hydrate.

This way, you can focus on what you *need* to update within your entity registry - reducing unnecessary memory usage and dependency injection in your service. 

To enable partial hydration, first:
- Define a partial contract. Blade will only fulfill what you need from the contract.
- Send your partially hydrated data. Blade will nullify any unnecessary data that your excluded services won't be using.

Note: Partial hydration is designed for microservices / API endpoints, that wants to use the same AutoBlade instance as a unified packaged state controller. In this situation, when creating a new entity, you would need to "seed" the entire root blade. But if you only need to update one domain, you would be able to partially hydrate that. Just exclude unnecessary repositories from your partial blade contract. Our dev tools will help automatically formulate a schema necessary to fulfill the partial contract for you!

Blade also supports exporting/packaging partial contracts, which you can safely import into your microservices.