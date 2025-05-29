This recipe describes how to build a VR drum kit using the Meta Quest 2 headset, where the controllers are virtual drumsticks, and Thrustmaster T-LCM racing pedals control the bass drum and hi-hat sounds.

# Requirements

### Hardware
* VR-ready PC/Laptop (Windows based)
* Meta quest 2
* Racing Pedals: Thrustmaster T-LCM
* Hex wrench (optional, for fine-tuning the pedals)

### Software
* Unity Version 2022.3.X LTS (tested with 2022.3.59f1 LTS)
* Meta XR SDK
* Android Build Support for Unity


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

## Drum Triggerzones
This section explains how to implement interactive trigger areas for the toms and cymbals in the VR drum set. Each trigger represents a surface that reacts when hit by the virtual drumsticks.


All upper drum elements are organized under a parent GameObject named _**DrumSetTrigger**_. Each individual drum element (e.g. toms, crash cymbal, ride cymbal) is represented by a dedicated child GameObject:

* TomHighTrigger
* TomMidTrigger
* TomLowTrigger
* CrashTrigger
* RideTrigger
* CymbalTrigger

These objects serve only as interaction zones and do not include visible geometry. The visual models of the drums and cymbals are placed separately in the scene.


## Audio

## Pedals

The base drum and HiHat in this setup are triggered using external USB pedals. This section explains how to bind the pedal using Unity’s Input System and trigger the drum sound accordingly.

**1. Identify the Pedal Axis**

Before creating an input binding in Unity, check which physical pedal maps to which axis:
* Go to https://gamepad-tester.com in a browser.
* Press each pedal and observe which axis value changes.
* Note the axis (e.g. Axis 0 or Brake) that corresponds to the pedal you want to use for the base drum and a second one for the hihat.

**2. Create an Input Action**

In Unity, create a new Input Actions asset in the Project window:
* Right-click → Create > Input Actions → name it PedalControls.inputactions.
* Double-click the asset to open the Input Actions editor.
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

# Reference Links
* original drum set model: https://www.blenderkit.com/asset-gallery-detail/20c82067-48ac-498f-9459-2f3c1cee5607/
* original audio samples: https://ml-sound-lab.com/pages/ml-drums
* floor material (wood): https://www.blenderkit.com/asset-gallery-detail/0eef2ff0-af3c-4f9d-85e7-2e4d0fc42bc2/
* wall material (concrete): https://www.blenderkit.com/asset-gallery-detail/2e5dd122-1c7a-40a5-b106-96369b076461/
* carpet: https://www.blenderkit.com/asset-gallery-detail/6e553db3-0fda-4feb-ba60-bf15bf40a97c/
* 

