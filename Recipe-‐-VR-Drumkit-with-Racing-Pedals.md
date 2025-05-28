This recipe describes how to build a VR drum kit using the Meta Quest 2 headset, where the controllers are virtual drumsticks, and Thrustmaster T-LCM racing pedals dynamically control the bass drum and hi-hat sounds.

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
1. Create a new Unity 3D project using Unity version 2022.3.x LTS
(confirmed working with 2022.3.59f1 LTS)

2. Enable XR Plugin Management
* Go to Edit > Project Settings > XR Plugin Management
* Under the Android tab, enable Meta XR support

3. Install Meta XR SDK via Package Manager
* Open Window > Package Manager
* Install Meta XR All-in-One SDK

4. Adjust Build Settings
* Go to File > Build Settings → Select Android, then click Switch Platform
* Player Settings > Other Settings → Minimum API Level: 29
* Target Architecture: ARM64 only
* Scripting Backend: IL2CPP

5. Add XR Origin (VR Rig)
* Menu: GameObject > XR > XR Origin (VR)



# Asset Import

# Implementation
## Controller Interaction

## Audio

## Pedals

# Demo Results

# Reference Links
* original drum set model: https://www.blenderkit.com/asset-gallery-detail/20c82067-48ac-498f-9459-2f3c1cee5607/
* original audio samples: https://ml-sound-lab.com/pages/ml-drums
* floor material (wood): https://www.blenderkit.com/asset-gallery-detail/0eef2ff0-af3c-4f9d-85e7-2e4d0fc42bc2/
* wall material (concrete): https://www.blenderkit.com/asset-gallery-detail/2e5dd122-1c7a-40a5-b106-96369b076461/
* carpet: https://www.blenderkit.com/asset-gallery-detail/6e553db3-0fda-4feb-ba60-bf15bf40a97c/
* 

