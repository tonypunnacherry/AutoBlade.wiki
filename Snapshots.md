**Under development - feature not available yet**

Snapshots allow you to take a "picture" of your current application state. You can then serialize it (see next page) and flush it to a persistent state manager (such as a database).

This allows you to build **stateful applications** that have persistent memory. This is useful for live tree-based applications that orchestrate a front-end (including games). These are the types of applications that AutoBlade is built for.

Within each of your Blades, you can add `@Slice` annotations to your seed and services. This indicates that the Blade needs to copy the value in that field/method into a snapshot.

Usage:
- On your seed class or service implementation, you should add `@Slice(RecordClass.java)` - AutoBlade will attempt to automatically map your class to that record by finding matching field names.
- For explicitness, you can add `@Snap("RecordComponentName")` to individual fields/getter methods. AutoBlade will know to map that value directly to the record when creating snapshots. This should be done when there is a name mismatch, or you want to use a method value that is not already annotated with a relation to your field.

All snapshots are nested under the Blade they belong to. You aren't allowed to customize the snapshot contract, but you can reorganize it when writing your serializer (see next page).

If you'd to include all children under your Blade snapshot, you need to add a snapshot annotation to your repository that houses the children. 