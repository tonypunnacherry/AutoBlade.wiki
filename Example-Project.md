Global Membership System

```java
/** 
 * GLOBAL: Stored in the Global Cluster.
 */
@Persistent(provider = SqlStoragePolicy.class, table = "global_accounts")
public record AccountSnapshot(
    String accountName,
    boolean isActive
) {}

/** 
 * REGIONAL: Sharded by Country for GDPR/Performance.
 */
@Persistent(provider = CountryShardedSqlPolicy.class, table = "regional_persons")
public record PersonSnapshot(
    String fullName,
    String email,
    String phoneNumber
) {}

/** 
 * BRIDGE: Links the two; handles the cards.
 */
@Persistent(provider = SqlStoragePolicy.class, table = "memberships")
public record MembershipSnapshot(
    UUID accountId, // Logical FK to Global Account
    UUID personId,  // Logical FK to Regional Person
    List<Card> cards
) {}
```

Create your services
```java
public class CardService {
    private List<Card> cards = new ArrayList<>();

    @Slice(MembershipSnapshot.class)
    public List<Card> getCards() {
        return cards;
    }

    /**
     * TARGETED SNAP: Tells the State Machine exactly what changed.
     * AutoBlade maps "cards" to the component in MembershipSnapshot.
     */
    @Snap("cards") 
    public void add(Card card) {
        this.cards.add(card);
    }
}
```

```java
public class IssueCardAction {
    private final CardService cardService;

    @Inject
    public IssueCardAction(CardService cardService) {
        this.cardService = cardService;
    }

    public void execute(CardType type) {
        // 1. Validation Logic
        if (cardService.hasActiveCard()) return;

        // 2. State Mutation
        // The @Snap("cards") on the 'add' method triggers the delta tracker
        cardService.add(new Card(UUID.randomUUID(), type));
    }
}
```

```java
@Command
public class IssueCardCommand {
    /**
     * By injecting the Action, AutoBlade traces:
     * IssueCardAction -> CardService -> @Slice(MembershipSnapshot.class) -> ["cards"]
     */
    private final ForMember<IssueCardAction> issuanceScope;

    @Inject
    public IssueCardCommand(ForMember<IssueCardAction> issuanceScope) {
        this.issuanceScope = issuanceScope;
    }

    public void handle(UUID membershipId, CardType type) {
        // 1. Hydrate: Only the "cards" component of the MembershipSnapshot is loaded.
        // 2. Prune: Account and Person snapshots are NEVER touched.
        IssueCardAction action = issuanceScope.get(membershipId);
        
        // 3. Execute: Logic runs, calls CardService.add()
        action.execute(type); 
        
        // 4. Flush: @Snap("cards") was triggered. AutoBlade performs a delta-update.
        // 5. Cleanup: Stateless Pipe clears the memory.
    }
}
```