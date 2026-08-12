# Windgate Object Model
This page discusses the basic organization and functionality of in-game "things". You can think of it like a "central dogma" to the game's logic.

## Basic Info and Terminology
In Windgate, most physically represented (i.e. parented to `Workspace`) entities, such as tools, vehicles, and even players, are each associated with a game-defined **Object instance**. Object instances of the same type, like stone axes or furnaces, are defined by the same class-like **Object type**. In the codebase, an individual Object type is an organizational unit consisting a `Folder` containing of one or more `ModuleScripts` and a `Model` for the instances. Object instances and types are the fundamental  units of "being" that Windgate's code interfaces with. From here on, "Object" will loosely refer to both an individual type and instances of that type.

## Object Type Structure
Object types have presumably unique `Name` identifiers in the codebase. To be correctly identified by the game, the Roblox instance names of an Object type's `Folder` and all of its descendants must start with the type's `Name`.

Altogether, Object scripts function like a class definition for that Object type. There are two essential types of Object scripts, **Client** and **Server**, that handle Object instances' functionality on those different sides of the game. These scripts follow the naming conventions `Name_Client` and `Name_Server` respectively. Object types can also have a **Common** script, identified by `Name_Common`, that allows for type-specific code to be reused between client and server scripts.

In general, Object scripts consist of an import/`require` header section, initial Object instance property definitions, and then instance `Methods` that the game automatically binds to specific in-game events like a player equipping an item.

## Object Instance Structure
In game, Object instances are not stored in `Workspace`, although they can be accessed through their `Models`. Code-wise, Object instances are instances of `Tables`. Object instances can contain references to their own `Models` as well as other Objects. Importantly, <font color="red">Object instances are not persistent</font>; they are recreated from a saved state under various circumstances (including cell load), so referenced Objects may unexpectedly point to nothing.

## Mixins and Other Functionality
Objects primarily utilize the game's broader functionality by referencing module-like **Mixins** in their scripts' returned  `Mixins` value (different across client and server). In the codebase, Mixins are another type of organizational unit, implemented as individual `ModelScripts`. Referencing multiple Mixins will give an Object the combined functionality of all of them. 

Mixins can also reference other Mixins to access their functionality. A primary Object/Mixin that references a Mixin that has referenced other Mixins itself will also be able to access the indirectly referenced Mixins.
However, keep in mind that individual Mixins cannot be submitted/loaded in the sandbox like Objects.

Objects and Mixins may also make use of Windgate-specific **Singletons** and default Roblox **Services**. Singletons also cannot be submitted/loaded in the sandbox.

An Object types's scripts can also be referenced as Mixins in other derived types' scripts. This is already the case for the type's Common script in relation to its other scripts.

Anything referencing a native Windgate Mixin will ultimately reference `GlobalMixin` (needs verification).

## Mixin Overloading

An Object will often have `Methods` across its Mixins that have overlapping signatures. When a `Method` with a particular signature is called on an Object or Mixin, something interesting happens. Rather than calling the matching `Method` of the primary Object/Mixin immediately, the game builds a depth-first array of all of the Object/Mixin's directly and indirectly referenced Mixins and then calls the matching `Method` (if existing) on every Mixin in order. Thus, if you wanted to create a new tool (referencing mixin [`Tool`]()) with a custom use effect (bound to `self:Activate`), you wouldn't need to rewrite `Tool`'s `Activate` method while implementing the use effect in the new tool's own `Activate`.

## _G
roblox moderation ai flags anything with `_G.env.require` for self uploads

use `_G.env.get` instead (source: big faultio)

expand here