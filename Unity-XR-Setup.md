# Unity XR Setup (Draft)
_Note: UnityXR Support is currently on an experimental branch, but we expect it to be merged soon. In the meantime, this wiki page could change to reflect updates to the design._

Unity XR support enables developers to build for VSDK without importing the large support libraries provided by Oculus, SteamVR, and others. This streamlines setup and makes cross-platform development much easier. 

## Prerequisites

VSDK only officially supports the UnityXR SDK for Unity versions 2019.1 or greater. The reasoning behind this decision is that prior to 2019.1, Unity handled XR inputs as shoehorned additions to the standard input system, which was not optimal for multiple reasons. Post-2019, XR input is handled much more gracefully and we felt more comfortable supporting the new approach long term.

If you want to use the UnityXR SDK with older versions of Unity, it is possible, but you are on your own for resolving issues (although if you want to contribute solutions to the repo, the community would appreciate it).

## Setup

1. Create an empty project in Unity 2019.1 or later
2. Remove the Main Camera from the scene
3. Import the VSDK package into Unity
4. Drag the VRTK_SDKManager and VRTK_Scripts prefabs from the VIRTUOSO/Prefabs folder into the scene
5. Create an empty game object under the VRTK_SDKManager prefab and name it 'Unity XR':
    * Add a VRTK_SDKSetup script to the Unity XR object
    * On the VRTK_SDKSetup, choose the appropriate system from the quick select drop down (i.e., any of the systems starting with Unity that use the correct platform and VR system)
    * Select Simulator and No Hands for the Tracker and Hand SDK options
    * Drag the UnityBase_CameraRig object into the scene as a child of the Unity XR object
6. On the VRTK_SDKManager, click the 'Auto Populate' button to add Unity XR to the list of available SDKs
7. On the VRTK_SDKManager object, **uncheck** 'Auto Manage VR Settings'
8. Go to the Player Settings menu, check 'VR Supported' option under the XR Settings heading.
9. Click the + sign and **add** the appropriate XR platform for your project (it should match the platform on the Unity XR SDK Setup object), and **remove** the 'None' option from the list
10. Expand the VRTK_Scripts object and drag the LeftControllerScriptAlias and RightControllerScriptAlias into the corresponding script alias fields on the VRTK_SDKManager object
11. Add a visual representation for the controller models (for testing purposes, you can create two spheres, scale them to 0.1 in each axis, remove the collider component from each, and place one a child of the LeftControllerScriptAlias and the other as a child of the RightControllerScriptAlias)

Be sure to test your Unity XR setup in play mode.

## Pre-2019 Setup

_Note: we are not actively supporting pre-2019 UnityXR setups._

1. Follow the steps outlined in the first section
2. Go to the VSDK repo on GitHub and download the ProjectSettings/InputManager.asset file.
3. Copy the Input Manager file to the matching folder in your project

This setup should now work. Note that haptics are not available with this setup, but input should still work.
