A repository is a service that inserts, deletes, and retrieves entity blades in your system. AutoBlade automates the repository process, so you just need to define what repository services you require.

## Hierarchy

Blade maintains a graph of your entities, in an internal service called the `BladeRegistry`. The graph is determined by how you nest your objects within your repositories.

Suppose you want to create a graph structure `APP -> GAME -> TEAM -> PLAYER`, where an app can have concurrent games, multiple teams per game, and multiple players per team.

First, you would create a root blade for the app, then entity blades for each component (game, team, and player). Once your blades are created, you can create your repositories. The way you anchor these repositories determines your graph structure:
```java
@Repository
@Concurrent
@Source("Game")
public interface GameRepository {}

@Repository
@Anchored("Game")
@Source("Team")
public interface TeamRepository {}

@Repository
@Anchored("Team")
@Source("Player")
public interface PlayerRepository {}
```

The `@Anchored` annotation essentially attaches the repository to a parent scope. That means all teams will be nested underneath games, and all players will be nested underneath teams. This builds a hierarchy of entities in your app. The `@Concurrent` annotation indicates that there will be concurrent access from your repository, and that AutoBlade should ensure thread safety in lookup and creation operations.

The `@Source` annotation is now required to ensure that we build a clean graph.

## Building your repository

Currently, your repositories are empty. You need to add methods that perform actions on your repository. AutoBlade will generate the repository service for you, and you don't need to know the implementation at all!

Here is an example for TeamRepository, which also demonstrates AutoBlade's "deep search" capabilities:
```java
@Repository
@Anchored("Game")
public interface TeamRepository {
    @Create
    void createTeam(UUID teamId);

    @Lookup
    TeamBlade findTeam(UUID teamId);

    @Lookup
    Optional<PlayerBlade> findFirstPlayer(UUID playerId);
}
```

The `@Create` annotation tells AutoBlade to generate a creation method in your repository. It handles caching and data management for you. All you need to do is pass the **seed** you defined earlier.

The `@Lookup` annotation tells AutoBlade to generate a retrieval method in your repository. It handles searching within your repository, and is already optimized for runtime and concurrency. AutoBlade's seed contract only guarantees uniqueness within the parent repository. Since `PlayerBlade` is not a direct child of the game, you cannot get an immediate hashed result like `TeamBlade`. AutoBlade will still handle the search very efficiently, using an internal graph-based registry that it maintains. For deep searches, it is your responsibility to write the correct method header with an Optional return type, otherwise you will get a compile time error.

There are more built-in annotations that you can add. You can also compose your own repository methods, by defining an abstract class rather than an interface. You can call generated methods freely to compose your custom methods. You can also gain private access to the underlying data structures using getter annotations. See full documentation for examples.

## Injecting child services

In general, the repository should only be used to establish a hierarchy, as well as calling any entry points to that child. If you'd like to use a child service from a parent service, you can inject the following wrappers:

```java
ForPlayer<ProfileService>
OptionalForPlayer<ThemeService>
```

These will attempt to retrieve the service (using an internal repo) at runtime.

In general it's recommended you enter the scope of an individual entity before performing the activity. However, in some cases, you may want to perform a bulk event and may find it tedious to use an entry point for that update.

We also offer:
```java
ForEachPlayer<ProfileService>
OptionalForEachPlayer<ThemeService>
```

This way, you can "use" the service on every entity nested under the current parent. 