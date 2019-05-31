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
1. Create a new script, called `RespawnItemReaction.cs` and in Visual Studio (double click by default):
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

We can now test the Respawner:
1. Position the Respawner on top of one of the Tables in the scene
2. Drag the Test Item Prefab into the Item To Spawn field in Respawn Item Reaction

Enter playmode; the first item should spawn after a second of delay time and you should be able to grab and move more objects until you’ve reached the pool maximum. We’ll reuse this object to spawn in objects in the following sections. To prepare it for reuse:
- Drag the Respawner into the asset tab to create a prefab

When reusing, we’ll want to rescale the box collider to fit the item it is supposed to spawn.

## Data Model

The core concept of alchemy—whether historically or in fiction—revolves around the combination of ingredients to create new substances. In our Alchemy game, players will be adding Ingredients to a Cauldron to create potions. Ingredients will have the immediate effect of changing the color of the potion, but success or failure will be determined by whether or not they add the correct ingredients in the correct order (i.e., how well they can follow a recipe). The recipe portion will be covered in a later section. For this section, we will focus on creating Ingredients and a custom Reactor to change the potion’s color based on the ingredients added. 

_A custom Reactor is not a specific type in VSDK, but rather a design pattern we use to create effects tailored to a specific use-case. Custom Reactors trade flexibility and reuse for depth._

We will start by creating a class for Ingredient objects. We only have two models for ingredients—an Antler and an Onion—so to create variety between the ingredients we will change the color of the model and add a label for the name. Since we only need to set the color and text once, we will do so in the Start method which is called when the object is created by Unity.
- Create a new script called `Ingredient.cs`, and add the following code to it:
```C#
using UnityEngine;
using TMPro;
/// <summary>
/// Controls the data and appearance of an ingredient.
/// Updated: May 2019
/// </summary>
public class Ingredient : MonoBehaviour
{
    #region Public Variables
    [Tooltip("The primary color of the ingredient, both for appearance and how it affects potion color")]
    public Color ingredientColor = Color.blue;
    [Tooltip("The name of the ingredient for both the label and use in recipes")]
    public string ingredientName = "Ingredient";
    #endregion

    #region Unity Methods
    public void Start()
    {
        // find the main mesh of this ingredient and recolor it; the label also has a mesh renderer so we need to ignore the TMP mesh
        foreach(MeshRenderer potentialMeshObject in GetComponentsInChildren<MeshRenderer>())
        {
            if(potentialMeshObject.gameObject.GetComponent<TextMeshPro>() == null)
            {
                potentialMeshObject.material.color = ingredientColor;
            }
        }
        // find and update the label text
        TextMeshPro ingredientText = GetComponentInChildren<TextMeshPro>();
        if(ingredientText != null)
        {
            ingredientText.text = ingredientName;
        }
    }
    #endregion
}
```

Next, we will build an ingredient object:
1. Create an empty object and name it after the ingredient (see list below for inspiration)
2. Reset the transform to 0,0,0
3. Navigate to the tutorial prefabs: Assets/Tutorial Assets/Prefabs/Alchemy and select either the Antler or Onion prefab and add it as a child of the new ingredient object
4. Add a Box Collider to the Empty GameObject you created, and scale it to fit the mesh. This will look like the below:
![Onion with a box collider](/images/alchemy/onion_box_collider.png)
5. Add a Rigidbody component and ensure Use Gravity is **checked ** (we’re no longer in space, and players need to be able to throw ingredients!)
6. Add a VRTK_InteractableObject component and **check ** ‘Is Grabbable’. For this example, leave the “Hold Button to Grab” option enabled. This will produce a more natural grab and drop mechanic.
7. Add the Ingredient script and pick a name and color for the ingredient

Next, let’s create a label for our ingredients, so users can tell what the name of the ingredient is:
1. Import TextMeshPro if you haven’t already
    - In Unity 2018.3, this is done by clicking Window > Package Manager, searching for TextMeshPro and clicking ‘Install’
    - Navigate to Window > TextMesh Pro > Install TMP Essentials to finish TextMeshPro setup
2. On the ingredient’s root object, right click and add 3D Object > Text Mesh Pro Text
3. Change the text to ‘Default’ and rescale until the text is the desired size (we found 0.05 scale to be readable with a font size of 36); center the text and reposition the label as desired. We also recommend adding an outline to the text to make it more readable. Our final settings are shown below.

_You may see errors from TextMeshPro during this process while in the prefab view; this is normal._

![Our text settings](/images/alchemy/text_settings.png)

Finally, create a prefab of the Ingredient:
1. Save this new Interactable Onion (or Antler) as a prefab within your Assets by dragging it from the hierarchy to the Assets folder
2. Create a second prefab for the alternate model by right clicking on the prefab in the scene view and selecting ‘Unpack Prefab’. Remove the model and replace it with the other ingredient prefab. Rescale the box collider and adjust the text position as needed before creating a new prefab.

If you need some inspiration, here are some name-mesh-color combinations to try:
- Yellow Onion – Onion – Yellow
- Shallot – Onion – Purple
- Chives – Onion – Green
- Raddish – Onion – Red
- Antler – Antler – Yellow/White
- Ox Horn – Antler – Red
- Giant Thorn – Antler – Green
- Garlic – Antler – Yellow/Orange

Once you’ve made a prefab using each of the models (i.e., Antler or Onion),, you can then use prefab variants to quickly create new ingredients. 
- To create a prefab variant, right click on the prefab and click Create > Prefab Variant. 

Next, let us create Respawner objects in the scene and change their item to spawn fields to the different ingredients you’d like to have in the scene:
1. Drag the Respawner prefab into your scene and position it on top of one of the tables in the scene
2. Drag the prefab you'd like to respawn into the Item to Spawn field
3. Resize the collider on the respawner to fit the new item to spawn. 
4. Rotate the Respawners so that new ingredient labels point towards the player. You’ll likely want a single respawner for each ingredient type. 

This is the beginnings of your ingredient toolbench! 

![Our ingredient bench](/images/alchemy/sample_ingredient_bench.png)

Next, we are going to create a script that acts as a custom reactor and controls the color of the eventual potion we are creating that will be located in a cauldron. The driving logic is simple; any time an interactable object enters the interaction area, if it is an ingredient then the object will interpolate between the current color of the liquid and the color of the Ingredient and assign the new value to the Cauldron’s mesh. 

_We will be interpolating over the HSV color space rather than over RGB as RGB interpolation can look very unnatural—we recommend reading [Alan Zucconi’s article on color interpolation](https://www.alanzucconi.com/2016/01/06/colour-interpolation/) if you are interested in learning more. _


Create a new script called `CauldronManager.cs`. Below is the complete code listing for the Potion Manager class. We will discuss what’s happening below.

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using CharlesRiverAnalytics.Virtuoso.InteractionAreas;
/// <summary>
/// Reacts to Interaction Area events to drive the color of the potion.
/// </summary>
[RequireComponent(typeof(InteractionArea), typeof(BoxCollider))]
public class CauldronManager : MonoBehaviour
{
    #region Public Variables
    [Tooltip("The default color for the liquid in the Cauldron. By default, this is a translucent blue.")]
    public Color startingColor = new Color(0, 0, 1, 0.5f);
    #endregion
    #region Control Variables
    // The interaction area on this object that interacts with ingredients
    protected InteractionArea cauldronInteractionArea;
    // the material on the objectMesh that maps to the surface of the liquid in the cauldron
    protected Material liquidSurfaceMaterial;
    // the current color of the liquid in the cauldron
    protected Color currentColor;
    // the cauldron's model
    protected MeshRenderer objectMesh;
    #endregion
    #region Color Management
    /// <summary>
    /// Handles the Object Entered event sent by the interaction area
    /// </summary>
    public void OnObjectEntered(object o, InteractionAreaEventArgs args)
    {
        Ingredient ingredient = args.interactionObject.GetComponent<Ingredient>();
        if (ingredient != null)
        {
            AdjustColor(ingredient.ingredientColor);
        }
    }

    /// <summary>
    /// Changes the color of the potion
    /// </summary>
    /// <param name="color"></param>
    public void AdjustColor(Color color)
    {
        float ingredientH, ingredientS, ingredientV;
        float currentH, currentS, currentV;
        Color.RGBToHSV(color, out ingredientH, out ingredientS, out ingredientV);
        Color.RGBToHSV(currentColor, out currentH, out currentS, out currentV);
        Color newColor = MixHSV(currentH, currentS, currentV, ingredientH, ingredientS, ingredientV);
        // preserve transparency, since the interpolation function doesn't include alpha
        newColor.a = currentColor.a;
        currentColor = newColor;
        liquidSurfaceMaterial.color = newColor;
    }

    /// <summary>
    /// Interpolates between two HSV values and returns an RGB color
    /// </summary>
    protected Color MixHSV(float h1, float s1, float v1, float h2, float s2, float v2)
    {
        float hueDistance = h1 - h2;
        float mixedHue = 0.0f;
        if (h1 > h2)
        {
            float hTemp = h2;
            h2 = h1;
            h1 = hTemp;
            hueDistance = -1 * hueDistance;
        }
        if (hueDistance > 0.5)
        {
            h1 += 1;
            mixedHue = (h1 + 0.5f * (h2 - h1)) % 1;
        }
        else
        {
            mixedHue = (h1 + 0.5f * (h2 - h1));
        }
        return Color.HSVToRGB(mixedHue, (v1 + v2) / 2.0f, (s1 + s2) / 2.0f);
    }
    #endregion
    #region Unity Methods
    public void Start()
    {
        // find the components needed for this script
        cauldronInteractionArea = GetComponent<InteractionArea>();
        objectMesh = GetComponentInChildren<MeshRenderer>();
        // grabs the liquid surface material; this is specific to the model in the Tutorial Assets
        liquidSurfaceMaterial = objectMesh.materials[1];
        liquidSurfaceMaterial.color = startingColor;
        currentColor = startingColor;
        // subscribe to the interaction area events
        cauldronInteractionArea.ObjectEnteredInteractionArea += OnObjectEntered;
    }
    #endregion
}
```
Starting at the top of the script, you’ll notice we used an RequireComponent statement:
```C#
[RequireComponent(typeof(InteractionArea), typeof(BoxCollider))]
```
This tells Unity that if we put this script on an object without an Interaction Area and/or a Box Collider, it should add whichever are missing. While not essential, this will save a few clicks when setting up the Cauldron object.

The only public variable in this script is the Starting Color of the liquid. We set the default to be a translucent blue to represent water.

The `OnObjectEntered` method is used to respond when an Interactable Object enters the area. If the Interactable Object is an Ingredient, it updates the color of the potion.

```C#
public void OnObjectEntered(object o, InteractionAreaEventArgs args)
{
    Ingredient ingredient = args.interactionObject.GetComponent<Ingredient>();
    if (ingredient != null)
    {
        AdjustColor(ingredient.ingredientColor);
    }
}
```

What you can take away from this sample is that custom Reactors enable developers to drive effects based on data tied to the objects. However, there is a tradeoff because the final result is less reusable—the decision on when to use a generic Reactor versus a custom Reactor is up to the developer.

After the event handling code, we have a few methods for interpolating colors and setting the color of the main mesh. At the bottom of the file is the Unity Start method which sets up the control variables and sets the `OnObjectEntered` method to be an event listener:
```C#
cauldronInteractionArea.ObjectEnteredInteractionArea += OnObjectEntered;
```
Now we can set up the Cauldron object:
1. Find the Cauldron object in your scene
2. Add the Cauldron Manager script (which will automatically add an Interaction Area and a Box Collider) to the Cauldron
3. Scale the box collider to roughly fill the Cauldron (we are using the box collider because it is the only collider with a flat surface, even if it doesn’t fit the Cauldron well). This should look like the following when complete
![Cauldron box collider](/images/alchemy/cauldron_box_collider.png)
4. Mark the box collider as a trigger

At this point, you should be able to toss your ingredients into the Cauldron. The Cauldron’s brew will change color based on the color of the ingredient. 

This has been quite the section! After all that work, we have something that is almost a game! Go ahead and try it out. In the next section, we are going to introduce a few more elements that will turn this sandbox experience into a game, including a scoring system.

![The potion changes color when ingredients are added](/images/alchemy/cauldron_potion_color_change.png)





