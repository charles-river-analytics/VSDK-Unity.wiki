# Chapter 2: VSDK for Production

In this tutorial, we will dive deeper into VSDK, focusing more on how we can leverage VSDK’s framework with custom code in order to maximize flexibility. This section will introduce coding concepts including custom reactions, custom interaction areas, and custom reactors. 

From a content perspective, we will be building an Alchemy Simulator. In this game, the user will mix ingredients in a cauldron to change the color and makeup of the potion within. They will then be able to fill a bottle to preserve the generated color and pour that potion into a miniature cauldron to receive points.

If you haven't completed [First-Time Setup](Prerequisites-and-First-Time-Setup) and [Chapter 1: VSDK for Prototyping](Space-Station-Tutorial) yet, we recommend completing those first.

## Setting the Scene

Before we dive into the code portions, we will set up the game level to add a little flavor and make the player feel more like they are in a secret alchemy lab and less like they are floating in the void.
1. Create a new scene and set up the SDK Manager and Scripts as described in the Setup Tutorial.
2. Add the main level geometry: find the Cave prefab in Assets/Tutorial Assets/Prefabs/Alchemy folder and drag it into the scene. Reset the location to 0, 0, 0.
3. Find the Cauldron prefab in the Assets/Tutorial Assets/Prefabs/Alchemy folder and drag it into the scene. Position it so that it is in front of the player but comfortably reachable (and test it in VR to make sure!). 
4. Drag in two copies of the Table prefab in the same folder and position them to either side of the player start point. These tables will hold Ingredients and Potion Bottles in later sections, so make sure they are at comfortable heights. If not, you can scale them along the Y axis accordingly.
5. Drag in two copies of the Torch prefab in the same folder and position them behind the cauldron. Finally, delete the directional light to give the level a cave-like feel. 

[[/images/alchemy/scene_setup.png|Example scene setup]]

## Item Respawner

We are going to start by implementing a reusable item respawner prefab. In addition to introducing custom reactions, this prefab is exceedingly useful—often you will want more than one of an item, so having a quick and easy way to spawn more objects on the fly is essential.

All reactions extend a base class called GenericReaction, which has two special methods: StartReaction and StopReaction. Each reaction method accepts a few event arguments as parameters, including a reference to the game object triggering the reaction. As a rule, try to keep reactions as generic as possible; by doing so, you will both keep your Reactions reusable and easy to maintain. If a reaction requires a lot of unique processing and/or state data, you may want to consider a custom reactor instead which can more easily deal with complex interactions.

For our RespawnItemReaction, we want to spawn an object based on a prefab when the reaction is triggered (i.e., when StartReaction is called). From a user-facing perspective, we want this to happen when the user removes the previously spawned object from the spawn point (and during startup). In order to prevent accidental object spawning, we will only allow the most recently spawned object to trigger the respawn of the next item. Additionally, we want to limit the number of objects spawned to prevent the user from spawning too many—this is crucial as large numbers of unexpected objects can lead to performance problems. 

As a final consideration, we also do not want the objects to respawn instantly, as this can also lead to some problems and unnecessary collisions. Logic and considerations like this will largely be left up to the developer.

From a high level, we will need to do the following to build an item respawner:
1. Create a RespawnItemReaction
2. Tie the RespawnItemReaction to an Interaction Area via the ObjectExitedInteractionArea event
3. Turn the completed object into a prefab for reuse

**First, set up a blank script and a few game objects:**
1. Create a new script, called `RespawnItemReaction` and in Visual Studio (double click by default):
    - Add `using CharlesRiverAnalytics.Virtuoso.Reaction;` and `using System;` to the top of the file
    - Change the base class of `RespawnItemReaction` from `Monobehaviour` to `GenericReaction`
    - _If you are a programmer, you may be wondering why GenericReaction is not an abstract class. Unity has issues serializing classes with abstract base classes, which is why we chose not to make GenericReaction abstract._
2. Create an empty game object in the scene and name it ‘Respawner’. Then:
    - Add a Box Collider, an Interaction Area, a RespawnItemReaction, and a Reactor
    - Set the Event Sender field in the Reactor to the Interaction Area by dragging the Interaction Area component into the field on the Reactor
    - On the Reactor, expand the ObjectExitedInteractionArea section and add the RespawnItemReaction to the list
    - On the Box Collider, set the Is Trigger field to true; resize the Box Collider to be 0.2 in each axis

We’ll also want an item prefab to test our respawner:
    - Create a an empty object and name it ‘RespawnTestPrefab’
    - Add a Cube as a child of the Test Item Prefab and adjust its scale to 0.1 in each axis
    - Add a VRTK_InteractableObject script to Test Item Prefab and **check ** 'Is Grabbable'.
    - Add a RigidBody and **check ** ‘Use Gravity’
    - Reset the RespawnTestPrefab’s transform to 0,0,0
    - Drag Test Item Prefab into the Asset view to create a prefab
    - Delete the original Test Item from the scene

Now that we have everything set up, let’s add some variables to the `RespawnItemReaction` script. We’ll need a public field for the prefab we want to spawn and a public integer for the maximum number of items to spawn. We’ll also want a private game object field for the most recent game object spawned and an integer to count how many items have spawned so far. Update your code to include the following variables:

```C#
    #region Public Variables
    [Tooltip("The prefab of the object to spawn")]
    public GameObject itemToSpawn;
    [Tooltip("How many items this point can spawn in total")]
    public int maxNumberOfItems = 5;
    #endregion

    #region Control Variables
    // tracks the last object spawned
    private GameObject lastItemSpawned;
    // how many objects have been spawned so far
    private int numberOfItemsSpawned = 0;
    #endregion

```

_Note that we have used region tags; this helps keep code organized and in some editors (e.g., Visual Studio) you can collapse regions to hide them when not in use._

Next, let us start working on the `StartReaction` behavior (we will not need a `StopReaction` behavior). First, we’ll want to check the event args to see if the game object in the event is the last spawned item. This will require adding: `using CharlesRiverAnalytics.Virtuoso.InteractionAreas;` to the top of the script.
 
_The method signature for StartReaction should seem familiar if you’ve worked with event-driven systems in the past. The method is driven by C#’s event system._

```C#
    public override void StartReaction(object o, EventArgs e)
    {
        InteractionAreaEventArgs eventArgs = (InteractionAreaEventArgs)e;
        if(eventArgs != null)
        {
            if(lastItemSpawned != null && lastItemSpawned == eventArgs.interactionObject)
            {
                // TODO
            }
        }
    }

```

Finally, let us add a coroutine to spawn the item. We will use a coroutine so that we can implement a delay in respawn time, in order to prevent collision between spawned objects. We will also need to add another variable to control the delay time:
```C#
    [Tooltip("How long to wait before respawning the item")]
    public float respawnDelay = 1.0f;    

    
    public IEnumerator SpawnItem()
    {
        //set to null so we don't queue up more spawns
        lastItemSpawned = null;
        if (numberOfItemsSpawned < maxNumberOfItems)
        {
            numberOfItemsSpawned++;
            yield return new WaitForSeconds(respawnDelay);
            lastItemSpawned = Instantiate(itemToSpawn, transform);
        }
    }

```

The final version of the code, with the coroutine calls, is below. 

_We are attempting to demonstrate some best practices for code documentation as well. Even if you are writing code only for yourself, comments on classes, fields, and methods as well as good organization through regions will increase readability and maintainability. Refer to [our contributor guidelines](https://github.com/charles-river-analytics/VSDK/blob/master/CONTRIBUTING.md) for more information._

```C#
using System.Collections;
using UnityEngine;
using CharlesRiverAnalytics.Virtuoso.Reaction;
using CharlesRiverAnalytics.Virtuoso.InteractionAreas;
using System;

/// <summary>
/// This Reaction respawns an item when StartReaction is called. 
/// It has no StopReaction behavior (GenericReaction is not abstract, so it does not need an override)
/// Updated: May 2019
/// </summary>
public class RespawnItemReaction : GenericReaction
{
    #region Public Variables
    [Tooltip("The prefab of the object to continuously respawn")]
    public GameObject itemToSpawn;
    [Tooltip("How many items this point can spawn in total")]
    public int maxNumberOfItems = 5;
    [Tooltip("How long to wait before respawning the item")]
    public float respawnDelaySec = 1.0f;
    #endregion

    #region Control Variables
    // tracks the last object spawned
    private GameObject lastItemSpawned;
    // how many objects have been spawned so far
    private int numberOfItemsSpawned = 0;
    #endregion

    #region Reaction Methods
    /// <summary>
    /// If the Reaction is called by an Interaction Area Event and the InteractableObject
    /// involved in the event is the object spawned last by this script, then spawn a new item.
    /// </summary>
    public override void StartReaction(object o, EventArgs e)
    {
        InteractionAreaEventArgs eventArgs = (InteractionAreaEventArgs)e;
        if (eventArgs != null)
        {
            if (lastItemSpawned != null
                && lastItemSpawned == eventArgs.interactionObject)
            {
                StartCoroutine(SpawnItem());
            }
        }
    }
    /// <summary>
    /// This coroutine spawns a new item after a delay, unless this script 
    /// has already spawned its maximum number of items.
    /// </summary>
    public IEnumerator SpawnItem()
    {
        //set to null so we don't queue up more spawns
        lastItemSpawned = null;
        if (numberOfItemsSpawned < maxNumberOfItems)
        {
            numberOfItemsSpawned++;
            yield return new WaitForSeconds(respawnDelaySec);
            lastItemSpawned = Instantiate(itemToSpawn, transform);
        }
    }
    #endregion

    #region Unity Methods
    void Start()
    {
        // spawn the first item
        StartCoroutine(SpawnItem());
    }
    #endregion
}
```
