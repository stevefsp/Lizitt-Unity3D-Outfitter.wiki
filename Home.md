# Introduction

## Core Components

### Outfit

The outfit represents the primary physical representation of the agent's body in the scene, including skinned meshes, colliders, animators, etc.  It is the core component around which all others are organized.  An outfit can have mount points for attaching accessories. Body parts can be used to define and manage higher resolution collision detection than provided by the primary collider.  Outfit materials can be defined and used to assign materials using well know names such as 'body', 'team', etc.  (No need for the user to know where the materials reside on the outfit.)

Any component based on the `Outfit` abstract class can be an outfit.  `StandardOutfit` implements all standard features.

[An Introduction to the Outfit](https://vimeo.com/159148215)

### Accessory

Accessories are components that are 'attached' to mount points.  (What exactly attached means depends on the accessory and mount method)  An accessory can be a physical item such as a hat, glasses, weapon, etc.  Or it can be purely functional such as a perception system.  Mount points are usually part of an outfit, but they can be owned by anything.  The accessory may define its own mount process, or it may use one or more mounters to allow it to mount to differnt locations in different ways.  (E.g. A mounter to attach to the right hand, a mounter to attach to the upper back, and mounters to animate back and forth between the two.)

Any component based on the `Accessory` abstract class can be an accessory.  `SimpleAccessory` has a built in mounter that will immediately attach to a single location with optional position and rotation offsets.  `StandardAccessory` can support an arbitrary number of mounters of any type, include custom mounters.

A mounter can be any `UnityEngine.Object` that implements the `IAccessoryMounter` interface.  This allows a mounter to be designed as a `MonoBehaviour` that services a single accessory, or a `ScriptableObject` asset that concurrently supports any number of accessories.

[An Introduction to Accessories and Mounters](https://vimeo.com/159439363)

### Body

The body is useful for situations where overrides and persistance need to be applied to an outfit or outfits.  Any number of custom overrides and custom persistance/synchronization can be added to a body.  For example there are components for sychronizing outfit materials and collider settings as outfits are swapped out.  Another example is accessories.  When added to a body, the body will mount the accessory to its outfit if it can.  If it can't, it will store it for later.  When outfits are swapped, the body will mount/transfer accessories automatically.

Any component based on the `Body` abstract class can be a body.  The included `StandardBody` impelents all standard behavior.  

[An Introduction to the Body](https://vimeo.com/159569866)

## Support Components

### Observers

The primary way of extending the core components is through the use of observers.  When an observer is added to a component it can receive and respond to component specific events.  There are three types of observers: `IAccessoryObserver`, `IOutfitObserver`, and `IBodyObserver`.  An observer can be any `UnityEngine.Object` that implements the appropriate interface.  This allows an observer to be designed as a `MonoBehaviour` that services a single component, or a `ScriptableObject` asset that concurrently supports any number of components.