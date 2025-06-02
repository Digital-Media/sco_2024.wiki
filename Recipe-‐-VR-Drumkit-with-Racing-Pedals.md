This recipe describes how to build a VR drum kit using the Meta Quest 2 headset, where the controllers are virtual drumsticks, and Thrustmaster T-LCM racing pedals control the bass drum and hi-hat sounds.

# Requirements

## Hardware
* VR-ready PC/Laptop (Windows based)
* Meta quest 2
* Racing Pedals: Thrustmaster T-LCM
* Hex wrench (optional, for fine-tuning the pedals)

## Software
* Unity Version 2022.3.X LTS (tested with 2022.3.59f1 LTS)
* Meta XR SDK
* optional: blender or similar software to edit 3D models/.fbx files
* optional: audacity, cubase or similar audio software to edit sounds

# Installation & Setup
## Meta/Occulus
_skip this step and jump to_

1. 
2. Enable Developer Mode on your Quest via the Meta app
3. Connect Quest via USB cable

## Unity 
_skip this step and jump to_


## Create New Unity Project

Create a new Unity 3D project using Unity version 2022.3.x LTS
(confirmed working with 2022.3.59f1 LTS)

# Asset Import

# Implementation
## Controller Interaction

The latest version of the Meta XR SDK (May 2025) provides preconfigured Building Blocks for controller tracking, which handle hand/controller movement and input without extra setup. We take advantage of this and simply attach drumsticks to the appropriate controller anchors.

No scripting or tracking configuration is needed.

---
**1. Add Meta XR Camera Rig**

Add the `[BuildingBlock] Camera Rig` from the Meta XR SDK to your scene, it already contains

- A working XR Origin with tracking space
- Anchors for hands, controllers and VR-eyes
- Full controller tracking, preconfigured for Meta Quest

You can find it under:  
`Meta XR Tools > BuildingBlocks > [BuildingBlock] Camera Rig`

Once in the scene, expand it and locate the anchor structure

![image](https://github.com/user-attachments/assets/19c26a48-bab7-4828-b76d-2c8f3d3380ec)

**2. Attach the Drumsticks**

* Create or import your stick model (e.g. a `.fbx`)
* Drag the stick object into the corresponding controller anchor:
   - `Drumstick_L` → under `LeftControllerAnchor`
   - `Drumstick_R` → under `RightControllerAnchor`
* Adjust the stick’s position and rotation so that it appears naturally held in VR
* Disable or delete all other children in this layer, otherwise the sticks will also follow the hands.

![image](https://github.com/user-attachments/assets/fdf9d57e-59f0-43eb-8e39-7a68d80c0110)


**3. Add Physics Components**

To enable collision with drum trigger zones, add the following to both stick objects:

   - `Capsule Collider` and align it with the stick length
   - `Rigidbody` and set to `isKinematic = true`
   - also under `Rigidbody` uncheck `use gravity`
   - Create a new tag `DrumStick` and assign it in the inspector to both drumsticks objects. This will help your logic when coding later.



## Drum Triggerzones
This section explains how to implement interactive trigger areas for the toms and cymbals in the VR drum set. Each trigger represents a surface that reacts when hit by the virtual drumsticks.

There are (more than) two ways to set up the interactive hit zones for each drum surface:

- If you want a quick working version using placeholder objects and automatic collider assignment, skip ahead to the [Just Make It Work (Fast Track)](#just-make-it-work-fast-track) section.
- If you prefer full control and want to manually position and configure everything, start here with the [Manual Setup](#manual-setup) below.

### Manual Setup

This method gives you full control over the placement, size, and naming of all trigger zones. It is especially useful if you want a clean scene structure and reduce code.

**1. Create a parent container**

* In the **Hierarchy**, right-click → `Create Empty`
* Rename it to `DrumSetTrigger`

This object will hold all the individual trigger elements.

**2. Add a trigger object**

* Right-click on `DrumSetTrigger` → `Create Empty`
* Rename the object (e.g. `CrashTrigger`, `TomHighTrigger`, etc.)
* In the **Inspector**, click `Add Component` → choose a `Box Collider`, `Sphere Collider`, or `Capsule Collider`
* Enable **Is Trigger** in the collider component
* Adjust the transform and collider dimensions so that it matches the hit zone of the corresponding drum surface

**3. Repeat for each surface**

Create a new child under `DrumSetTrigger` for every interactive part of the drum set and add the above components to each of them, e.g.:

- `TomHighTrigger`
- `TomMidTrigger`
- `TomLowTrigger`
- `CrashTrigger`
- `RideTrigger`
- `HiHatTrigger`
- `SnareTrigger`

Each of these will be used to detect hits from the virtual sticks.

_Note:_ 
Do not add any Mesh Renderer or Mesh Filter. These objects will be invisible in play mode.
If needed, assign a tag like DrumTrigger to all trigger objects for filtering in code.

![image](https://github.com/user-attachments/assets/134c1fae-8b95-4205-98dc-36185575c0cb)


---

### Just Make It Work (Fast Track)

This method uses visible placeholder spheres that you can move and see in the Scene view. A script will automatically assign colliders to these objects, saving setup time.

**1. Create a parent container**

* In the Hierarchy, right-click → `Create Empty`
* Rename it to `DrumSetTrigger`

**2. Add visual spheres as placeholders**

* Right-click on `DrumSetTrigger` → `3D Object > Sphere`
* Rename it (e.g. `TomLowSphere`, `CrashSphere`, etc.)
* Scale the sphere to match the desired hit area (e.g. X: 0.3, Y: 0.1, Z: 0.3)
* Copy + Paste + Adjust Sphere for every other interactive drum element

_Note:_ 
Use pink/untextured materials so the objects stand out clearly for debugging.
Once testing is complete, you can optionally delete the spheres or disable their renderers.

![triggerzones2](https://github.com/user-attachments/assets/1ca58190-a555-40ff-907e-d5ab2ddfb00c)


3. Run the collider assignment script

The script will add a `Capsule Collider` (or any other collider type you choose) to each sphere in the `DrumSetTrigger` hierarchy.

> This script will:
> - Loop through all child objects of `DrumSetTrigger`
> - Check for missing colliders
> - Add and configure a collider if needed
> - Optionally set "Is Trigger" to true automatically






## Audio

## Pedals

The base drum and HiHat in this setup are triggered using external USB pedals. This section explains how to bind the pedal using Unity’s Input System and trigger the drum sound accordingly.

**1. Identify the Pedal Axis**

Before creating an input binding in Unity, check which physical pedal maps to which axis:
* Go to https://gamepad-tester.com in a browser
* Press each pedal and observe which axis value changes
* Note the axis (e.g. Axis 0 or Brake) that corresponds to the pedal you want to use for the base drum and a second one for the hihat

**2. Create an Input Action**

In Unity, create a new Input Actions asset in the Project window:
* Right-click → Create > Input Actions → name it PedalControls.inputactions
* Double-click the asset to open the Input Actions editor
* Add a new Action Map, Name: Pedals
* Add new Actions to the Pedals map, Name: BaseDrum and Name: HiHat
* Action Type: Value
* Control Type: Axis
* Add a Binding, Click the + icon → Add Binding
* Click Listen, then press the pedal you want to use e.g. for the base drum

Unity will automatically assign the correct axis (e.g. <Gamepad>/rightTrigger or <Gamepad>/axis5).

Copy each path and save the asset.

**3. Read the Pedal Value in Script**

Create a script that reads the pedal value and triggers the base drum if the axis value passes a threshold. The following example will also create a small menu in unity's inspector to adjust the threshold sensitivity to your liking.

`code text`


# Demo Results


https://github.com/user-attachments/assets/2cd376ff-c1b6-432d-a69c-72d46995d2e2





# Reference Links
* original drum set model: https://www.blenderkit.com/asset-gallery-detail/20c82067-48ac-498f-9459-2f3c1cee5607/
* original audio samples: https://ml-sound-lab.com/pages/ml-drums
* floor material (wood): https://www.blenderkit.com/asset-gallery-detail/0eef2ff0-af3c-4f9d-85e7-2e4d0fc42bc2/
* wall material (concrete): https://www.blenderkit.com/asset-gallery-detail/2e5dd122-1c7a-40a5-b106-96369b076461/
* carpet: https://www.blenderkit.com/asset-gallery-detail/6e553db3-0fda-4feb-ba60-bf15bf40a97c/
* 

