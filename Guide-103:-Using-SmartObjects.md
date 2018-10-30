Basic use of *SmartData* involves *SmartObjects* and *SmartRefs*. *SmartObjects* hold data (and/or events), as discussed in the previous chapter, while *SmartRefs* link them to code and GameObjects. 

> Examples 01, 02 and 03 demonstrate much of what this chapter covers. It's recommended to explore them while reading.

# Introduction to *SmartRefs*
*SmartRefs* can be *Readers* or *Writers*. *Readers* only have read access to data, while *Writers* can read and write. This makes it easier to limit which parts of your game actually change data, and therefore easier to trace bugs.

There are different variants of *SmartRefs* but most share these features. Each *SmartType* has its own set of *SmartRef* variants - for instance, `FloatReader`, `BoolWriter` and so on.

*EventVars* are slightly different - they have `EventListener` (can only listen to events) and `EventDispatcher` (can listen to and dispatch events).

> *SmartVars* are plain, serializable C# classes. Declaring a public (or private `[SerializeField]`) *SmartRef* field in a `MonoBehaviour` class gives the inspectors shown below.

Here's an `IntReader`, `FloatWriter` and `EventListener` as they appear in the editor.

![](https://i.imgur.com/yXijAub.png)

* The *RW* label shows whether this is a *Reader* (**R**W) or a *Writer* (**RW**).
  * For events this is *Listener* (**L**D) or *Dispatcher* (**LD**).
* The field on the right shows the linked *SmartObject*.
  * Drag-and-drop *SmartObject* assets to set, like any other asset or prefab.
* Check *Auto Listen* for the attached `UnityEvent` to fire when *SmartObject's* value changes or it is dispatched.
  * Without *Auto Listen*, *Writers* will always fire their `UnityEvent` when *they* update the value, but not when something else does.
  * *Auto Listen* can also be set from code.
* The *V* dropdown is used to change the kind of *SmartObject* the *SmartRef* links to. By default this is a *SmartVar* (*V*) but other modes will be discussed in Guide sections 2 and 5.

![](https://i.imgur.com/KaNrzPO.png)

> It's possible to directly reference *SmartObjects* from code rather than going via *SmartRefs*. However, this removes the majority of the power of *SmartData* and is not recommended.

# Basic Patterns with *SmartData*
This section will show how to use *SmartObjects* in the Unity editor in three high-level ways.
* *SmartVars* as shared data
* *EventVars* for game events
* *SmartVars* as events with data payloads

### Using *SmartVars* as Shared Data
The simplest way to use *SmartData* is to share data between different parts of your game without hard-coding or coupling.

For example, storing the player's HP in a `FloatVar` gives easy access to anything which would need to know it. This avoids singletons, and makes it easy for coders and designers to get the data.

By using `FloatReaders` in all places except on the `Player` object itself, we can guarantee that only the `Player` can actually change their health. This might be through a modular `Health` or `Damageable` `MonoBehaviour`, or it might be rolled into a monolithic `Player` class.

> This is similar conceptually to having a static health property in the `Player` code: `public static float hp {get;  private set;}`

### Using *EventVars* for Game Events
Game-level events such as "Game started", "Player killed" and "Game paused" are needed in almost all games, and *EventVars* provide a simple, powerful high-level messaging system. *EventListeners* can be added to any GameObject or script - by designers or coders - which needs to respond to an event, without any hard-coding or coupling.

As with *Writers* for *SmartVars*, `EventVars` can only be dispatched by `EventDispatchers`. So it's easy to keep track of what parts of your game actually set these events off. Other objects can easily and safely respond to them via `EventListener`'s in-built `UnityEvent` or from code.

### Using *SmartVars* as Events with Data Payloads
*EventVars* are great for notifying objects across your game that something has happened. However, in many cases you need to pass some data as well.

For example, a "Level loaded" event might need to pass the name of the level. This is easily done with a *SmartVar* (i this case, a `StringVar`). *SmartVars* fire their events whenever their value is changed, or their `Dispatch()` method is called. This way, they can be used as typed events.

Note that this isn't mutually exclusive to the "shared data" use-case - you can check a *SmartVar's* value or just wait for an update event.

> When using a *SmartVar* strictly for a typed event, consider naming conventions such as "OnThingHappened" rather than "NameOfData". Naming conventions such as these - and use of the description field - help avoid miscommunications between coders and designers.