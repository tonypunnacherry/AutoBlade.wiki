This feature is NOT done. This is just a dump of ideas/proposals.

## Hydration
To LOAD the data from an external "source" into your Blades. This can populate your payload, repositories, as well as your individual snapshot values.

Two options: EAGER (hydrate immediately upon the creation of your Blade- otherwise load a new instance of the seed), or LAZY (hydrates only when a service requires access- thus data is pulled via a provider)

Storage strategies are attached to the seed. Blade will make a "manifest" that maps out the most efficient hydration/flushing strategy.

```java
@Seed(Anchor.USER)
// The user just lists the tiers. Your library coordinates the sequence.
@StorageTier(provider = RedisCache.class)
public record UserSeed(@Id UUID id) {}
```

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