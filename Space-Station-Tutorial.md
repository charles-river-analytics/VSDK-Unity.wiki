# Chapter 1: VSDK for Prototyping

VSDK can be used to rapidly prototype XR experiences, often with very little code. 
In this chapter we will create a Space Station Repair Trainer prototype in order 
to provide a tour of VSDK’s basic features and show how to build a 
simple virtual environment without code using the Reaction System.

## Setup

Create a new Unity project named 'Space Station Simulator' and set up a new scene as described in [First-Time Setup](/Prerequisites-and-First-Time-Setup.md)

## Interactable Objects

Now that we have a simple scene setup with an XR camera and controllers, 
let’s start building the Space Station Repair Simulator! 
If you haven’t done so already, download the VSDK tutorial asset pack from the latest release on the VSDK GitHub. 

In the **Space Stations Repair Trainer**, the user will be playing as an astronaut working on a small space station. 
Unfortunately, the air recycling system has stopped working due to a faulty CO2 Filter! 
The astronaut will need to repair the air recycling system by replacing the CO2 Filter 
and then welding a new panel on top of the CO2 Scrubber Box. 

In VSDK, the basic building blocks of interactivity are _Interactable Objects_. _Interactable Objects_ are objects that users
can pick up, move around, and use in other ways. _Interactable Objects_ can also interact with _Interaction Areas_, which 
represent spaces where the user can trigger events by manipulating objects in specific ways.

We have two _Interactable Objects_ we need to create for this scene: (1) the CO2 Filter; and (2) the Welder. 
We’ll come back to the Welder in a later section as it is a little more advanced. 
Let’s start with the filter: 
1. Find the model of the CO2 Filter in the “Tutorials/Prefabs/Space Station” folder and drag it into the scene view. Reset the position to 0, 0, 0. 
[[/images/space_station/reset_transform.png|A transform set to 0,0,0]]
 
To make the CO2 Scrubber interactive, we need to add two things: a collider, and a script that tells VSDK that this is an _Interactable Object_. 
2. Since the filter is roughly box shaped, add a Box Collider by pressing ‘Add Component’ in the inspector tab and typing in ‘Box Collider’. 
    - Then, press ‘Edit Collider’ on the Box Collider inspector and drag the edges of the box until the roughly align with the edges of the filter model (see below). 
    - If you are having trouble seeing the edges of the Box Collider, open the Physics Debug menu > Analysis > Physics Debugger and check the ‘Collision Geometry’ box that appears in the scene view
[[/images/space_station/co2_filter_collider.png|Example CO2 Filter Box Collider]]
3. Add a RigidBody component to the CO2 Filter in the same way as the box collider, by using the “Add Component” menu. This should be added on the same object, directly; uncheck ‘Use Gravity’ (we are in space, after all) and check ‘Is Kinematic’.
4. Next, click ‘Add Component’ again and start typing ‘VRTK_InteractableObject’ to add the required interactable object component. 
5. Under the ‘Grab Settings’ heading on the VRTK_InteractableObject, check the ‘Is Grabbable’ box and uncheck ‘Hold Button To Grab’. The component should now look like this:
[[/images/space_station/basic_interactable_object.png|CO2 Filter Interactable Object Setup]]

**Congratulations!** You’ve made your first _Interactable Object_; if you enter play mode in Unity, you should now be able to reach out and grab the filter and move it around. To grab an object, place the controller within its collider, and press the controller’s grip button—the button on the side of the controller. Press the button again to release the object.

_If the object is hard to reach, trying adjusting its position in the transform component until it is easily reachable in VR. A height (i.e., Y value) of about 1.2 is usually reachable for standing persons._

## Interaction Areas, Reactors, and Reactions

While moving around a single object in VR can be surprisingly fun, that alone does not make for an exciting experience. The astronaut needs to replace the CO2 Filter, so we’ll introduce an interaction area to allow the player to place the Filter into the CO2 Scrubber Box. 
- Find the CO2 Scrubber Box prefab in the VSDK Tutorial Pack/Prefabs folder and drag it into the scene. 
- Position the box so that it is easily reachable in the scene; setting the Y value of the transform to about 1.2 is typically a comfortable height. Adjust the X and Z values so that it is not colliding with the CO2 Filter.

To prepare the model as an interaction area, we will need to establish a collider on the object, and set it to a trigger. Next we will need an interaction area script, a reactor script, and a set of reaction scripts that combine to determine the object’s behavior.
- Place a Box Collider on the CO2 Scrubber Box object and tick the ‘Is Trigger’ box. Resize the box collider as before, but have it cover the empty space on the left side of the CO2 scrubber box instead of the whole object. This will indicate where the CO2 Filter will need to be placed, shown below in red.
- Add an Interaction Area script by clicking ‘Add Component’ and typing in ‘Interaction Area’ until the script becomes visible in the list and click it to add it to the game object.
[[/images/space_station/scrubber_box_collider.png|CO2 Scrubber Box Collider Setup]]
- Add an Interaction Area script by clicking ‘Add Component’ and typing in ‘Interaction Area’ until the script becomes visible in the list and click it to add it to the game object. 

_We’ll cover the inner workings of the Interaction Area script in later sections, but to summarize it generates events when the collider on the object interacts with Interactable Objects—e.g. when an Interactable Object enters, exits, or is used within the area._

We can make use of these events using what is called a _Reactor_, a script that maps events to _Reactions_. _Reactions are scripts with a common interface that perform actions in the scene._ For example, a _Reaction_ might play a sound, change a material, play haptic feedback, or lock an object to a certain spot. We’ll start by creating the _Reaction_:
- Create an empty object under the CO2 Scrubber Box and rename it ‘Snap Point’. The origin of the filter object will snap to this point, so move it towards the bottom of the empty space (you should see a small cylinder representing a pipe). This is shown below.
[[/images/space_station/scrubber_box_snap_point.png|CO2 Scrubber Box Snap Point]]
- On the Snap Point object, add a RigidBody, a FixedJoint, and a Snap Reaction using the Add component button. 
- On the RigidBody component **uncheck** ‘Use Gravity’ and **check** ‘Is Kinematic’. 
- The resulting object will look like the image below:
[[/images/space_station/scrubber_box_snap_reaction.png|CO2 Scrubber Box Snap Reaction]]
The next step is to add a Reactor to the interaction area. 
- Click on the CO2 Scrubber Box object and use the Add Component button to add a Reactor. 
- Click on the Interaction Area script attached to the same Scrubber Box and drag it into the Reactor’s Event Sender component field. This tells the Reactor what events to listen to. This is shown in its completed state below; each of the expandable areas represents an event sent by the Interaction Area that the Reactor can react to.
[[/images/space_station/scrubber_box_reactor.png|CO2 Scrubber Box Reactor]]
- Expand the ObjectEnteredInteractionArea event and press the plus sign to create a Reaction entry and tie it to the Snap Reaction by pressing the dot next to the field and finding the Snap Point in the scene object list. (Alternatively, you can drag the Snap Point directly from the hierarchy into the field)
The finished CO2 scrubber box object should look like this:
[[/images/space_station/scrubber_box_finished.png|Finished CO2 Scrubber Box]]
And the finished Snap Point object should look like this:
[[/images/space_station/snap_point_finished.png|Finished Snap Point]]
Go ahead and test. Now, when you grab and place the CO2 filter in the box, it should snap into place. You may want to adjust the snap point a bit until the filter looks like it fits naturally in the box (there should be no gap between the bottom of the filter and the box but a slight gap between the top of the filter and the box, see the image below for reference).
[[/images/space_station/first_reaction_complete.png|Your first reaction completed!]]
***Congratulations on completeing your first interaction!***

This shows that with just a few simple scripts, we can begin to prototype complex scenarios with ease. You would be surprised how many interactions consist of simply picking up an object and putting it in the right spot. In the next section, we will introduce some more complex behavior using more advanced interaction areas and reactions, including the Channel Interaction Area and the versatile Unity Event Reaction.




