# Entity Relations Usage guide

This document provides a general guide on how to use Entity Relations, without getting into details about how they work internally.

## Basic

A relation is an `EntityUid?` field in a component with `[AutoRelationField]` attribute applied.

`[AutoGenerateEntityRelations]` attribute can be applied to the component to automatically generate a system that handles all necessary steps for handling deletion of the relation:

```C#
[RegisterComponent, AutoGenerateEntityRelations]
public sealed partial class FooComponent : Component
{
    [DataField, AutoRelationField]
    public EntityUid? MyBar;
}
```

### Setting a relation

To set the entity relation to some entity and store it in a component, you can do this by depending on `EntityRelationsSystem`:

```C#
[Dependency] private EntityRelationsSystem _relations = default!;

private void OnUse(Entity<FooComponent> ent, ref UseInHandEvent args)
{
    _relations.SetRelation(ent.Owner, ref ent.Comp.MyBar, args.User);
}
```

In the example above, when an item with `FooComponent` is used in hand, it sets an entity relation from the item to the user entity.

When the user entity is deleted, the Entity Relation in `MyBar` field will be automatically set to `null`.

### Clearing a relation

To clear a relation to a certain entity, simply call the `ClearRelation` API method:

```C#
_relations.ClearRelation(ent.Owner,  ref ent.Comp.MyBar);
```

## Collections

Relations can also be stored as one of the basic C# collection types:
1. `List<EntityUid>`
2. `HashSet<EntityUid>`
3. `Dictionary<EntityUid, T>`
4. `Dictionary<T, EntityUid>`

In a component, they are defined just like the normal relation fields:

```C#
[RegisterComponent, AutoGenerateEntityRelations]
public sealed partial class FooComponent : Component
{
    [DataField, AutoRelationField]
    public List<EntityUid> MyBars = new();
}
```

With collections, you can both 'assign' a collection of entities to a collection of relations, which effectively replaces all relations stored inside, and also 'add' new relations on top of already assigned ones:

```C#
[Dependency] private EntityRelationsSystem _relations = default!;

private void SetFoo(Entity<FooComponent> ent, List<EntityUid> entities, EntityUid specialBar)
{
    // Clear all relations in MyBars, then Set relations to the provided entities.
    _relations.SetRelations(ent.Owner, ent.Comp.MyBars, entities);
    
    // Adds a relation to the list.
    _relations.AddRelation(ent.Owner, ent.Comp.MyBars, specialBar);
    
    // Adds a provided list of entities to the relations list.
    _relations.AddRelations(ent.Owner, ent.Comp.MyBars, entities);
}
```
