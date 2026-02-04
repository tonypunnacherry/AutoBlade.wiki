You can scope your services to individual entities, using the anchors you defined earlier.

Expanding from one of our earlier examples, suppose we have `App -> Groups -> Users`. You can define services scoped to the group level, and the user level, by anchoring those services.

To give the service permanent lifetime within your scope, you must use `@Scoped` rather than `@Singleton`. However, you can still use `@Transient` if the service provides a new instance per injection/request.

Here is an example:
```java
@Scoped
@Anchored(Anchors.USER)
public class MyUserService implements UserService {
    @Inject
    public MyUserService(GroupService groupService) { //todo }
}
```

The above example creates a scoped service that is unique to the user, and lasts for the entire lifetime of the user in your app session. It injects the group service for use. Child components always can inject services from their parent.

You can also always inject seeds into your services, whether it is from the same component, or any parent component. This means, you can easily inject the group ID and user data associated with your user, in case you need to use them for your service logic.