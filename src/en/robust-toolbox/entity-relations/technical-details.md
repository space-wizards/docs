# Entity Relations Technical details

This document explains how exactly entity relations work under the hood.

## Definitions

- `EntityRelationsComponent` - engine component that stores a list of entities this entity is linking to/linked by.
- `AutoGenerateEntityRelationsAttribute` - attribute applied to content components that automatically generates a system for handling entity relations.
- `AutoRelationField` - attribute applied to fields in content components to mark them for the code generator and allow them to be automatically cleared when the relation inside is deleted.
- `EntityRelationsSystem` - an engine system that provides the API methods to work with Entity Relations.
- **Content Component** - in this article, will be reffering to a user-made component that has a `AutoGenerateEntityRelationsAttribute` and containing data fields with `AutoRelationField`s.

## Main pipeline

At the current moment, Entity Relations work only on server. On client side all API methods of `EntityRelationsSystem` always do nothing. This may be changed in the future, in that case client will be able to have its own local entity relations.

### Assignment

When asssigning an Entity Relation between two entities, `EntityRelationsComponent` is ensured on both, and links to both entities are added to their internal lists.

### Deletion

When one of the entities gets deleted, it raises `EntityRelationDeleteEvent` that is automatically handled by the system that was automatically generated for each content component with `AutoGenerateEntityRelationsAttribute`. Here it checks if the relation exists and sets it to `null` if it matches, or removes it from a collection.

### Content Component removal

When a Content Component is removed, it automatically clears all of relations that are stored in its fields.

This is done to prevent 'dead' relations that point only in one direction from appearing.

### `EntityRelationsComponent` removal

There's also an edge case where the `EntityRelationsComponent` itself is removed from an entity. In that case a special `EntityRelationShutdownEvent` is raised, which sets all relations in all Content Components to `null`.

This also may be (theoretically) useful if an entity must be manually cut from the simulation entirely.

## Manual Entity Relations handling

If you need to implement entity relations on a non-standart collection or on a custom nested data structure, you will have to handle Entity Relations manually.

To do that, you must handle the 2 following events on your Content Component in your own system:
1. `EntityRelationDeleteEvent` - while handling this event, the component clear any references to the provided `Relation`.
2. `EntityRelationShutdownEvent` - must set all `EntityRelation` fields to `null`.

And also implement the `IRelationsComponent` interface and use the `AutoIncludeRelation` and `ClearRelation(s)` on all relations for Startup and Shutdown methods respectively in your Content Component.
