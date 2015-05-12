# Introduction

## Major Components

### BodyOutfit

An outfit represents the primary physical representation of the agent's body in the scene.  The combination of an outfit and its accessories is considered the agent's body.  While the outfit can be anything, such as  static mesh teapot, it is usually a traditional skinned mesh model with an animator.

The `BodyOutfit` is the base class.  Any component based on `BodyOutfit` can be an outfit.  The included `DerivedOutfit` is an outfit whose configuration is based on a prefab with various settings derived and applied after the prefab is instantiated.

### BodyAccessory

Accessories are components that are attached to mount points exposed by outfits. Often accessories are simple items such as hats, glasses, weapons, etc.  Or they may be complex animated items such as a fairy that flutters around the outfit as it moves.  They can also be non-visible items such as special colliders, a perception system attached to the head, etc.

Accessories may be defined as a permanent part of an outfit, or the body of a particular agent.  They can also be added and removed at runtime.  (I.e. An agent picks up or drops a weapon, ... or a fairy.)

The `BodyAccessory` is the base class.  Any component based on `BodyAccessory` can be an accessory.  The included `StandardAccessory` is a basic accessory that can enable/disable an object's renders when it is attached\detached.

### OutfitterBody

`BodyOutfits` and `BodyAccessory's` can be used independently.  But they are usually used with an `OutfitterBody`.  While outfits and accessories tend to be transient, the `OutfitterBody` is permanent. The `OutfitterBody` helps maintain proper body state as outfits and accessories change.  

When an outfit is assigned to a body the body will send out events so other component can respond.  Accessories can be added/removed from the body instead of the outfit.  In this case the body will make sure accessories are transferred between outfits as they change.  If an accessory can't be attached to a specific outfit it will be stored by the body in an inactive state until a new compatible outfit is assigned to the body.

The `OutfitterBody` is the base class.  Any component based on `OutfitterBody` can be a body.  The included `StandardBody` provides all standard body behavior.  

### Outfitter

The `Outfitter` can be used to define a group of outfits that are associated with a particular `OutfitterBody`.  It is then used to instantiate and apply the outfits to the body.