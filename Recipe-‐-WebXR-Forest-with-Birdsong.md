This recipe shows you how to set up a Web Extended Reality (WebXR) application where the user augments their environment with a relaxing forest with calming birdsong. Watch the video or use this link [https://fleurisma.8thwall.app/forest-scene/](https://fleurisma.8thwall.app/forest-scene/) on your smartphone to see what we are going to build. Ensure you have turned on audio.


https://github.com/user-attachments/assets/6026fc38-50d2-424b-95a1-be9443ec9adb


***

## Ingredients
* [8thWall Studio](https://www.8thwall.com/) - web based game engine
* [Scaniverse](https://scaniverse.com/) - mobile App
* [Blender](https://www.blender.org) - desktop application
* [poly.pizza](https://poly.pizza/) - web page
* Computer - Hardware
* Smartphone - Hardware
* (optional) Mixed-Reality-Headset like Meta Quest 3 - Hardware

***



## Setup
1. Create a free profile at [8thWall](https://www.8thwall.com/).
2. Get the [Scaniverse App](https://scaniverse.com/) from the App Store on your Smartphone.
3. Download and install [Blender](https://www.blender.org/download/) on your Computer.


## Instructions

### Step 1 - Scan the bird board
In the application the user stands in front of a bird board in the forest. To create a realistic 3d model of a bird board we are scanning a real object with Niantic's Scaniverse app. In the park of the town Hagenberg im Mühlkreis in Upperaustria stands a perfect bird board for our use case. Maybe you also have a similar one near you. If not you can also scan other appropriate objects for our scene such as a bush or a bench.

<image src="https://github.com/user-attachments/assets/b2c32207-1fa6-430c-bf40-5bdef310dc1e" width="40%" height="40%">

* Stand in front of the object you want to scan.
* Open the Scaniverse mobile app on your smartphone.
* Tab on the _"+"_ Button at the bottom of your screen.
* Select _"Mesh"_ (a digital representation of the object's surface made up of millions of rigidly defined and colored triangles)
* Select _"Large Object / Area"_.
* Now your camera should be activated. To start the scanning process tab on the _red circle_ at the bottom.
* Walk slowly around the object. Ensure you always hold your phone so the object is in the middle of the camera view.
* Walk at least two times around the object to collect enough data and capture it from multiple angles. 
* To stop the scanning process tap the _red circle_ again.
* Select the Processing Mode _"Detail"_.
<image src="https://github.com/user-attachments/assets/a6f16fea-ee7e-43c9-bac0-0382dce77b36" width="40%" height="40%">

* The data processing starts. It might take a couple of minutes to create the mesh. Keep the app open while processing.
* _"Save"_ your mesh.
* Tab on _"Share"_ at the bottom right corner.
<image src="https://github.com/user-attachments/assets/8b2ab449-a2c4-482d-a615-89ea048e0fb8" width="40%" height="40%">
 
* Select _"Export Model"_.
* Select _"GLB"_.
* Choose your favorite sharing option so that we can use the GLB object on the computer. I upload it to Google Drive and download the object on my computer.


### Step 2 - Take a picture of the bird board
Since the scanned 3d object has some holes in the center due to too little contrast. We will place a picture in front of this area of the bird board. If you scanned something else you can skip this step.

* Stand in front of the bird board (closer than before).
* Take a picture of the bird board with your mobile camera.
* See the image below for dimensions.
* Share the image so that we can use it on the computer.
<img src="https://github.com/user-attachments/assets/9ee1b660-0a91-4ae0-94dc-e77c49ff9d22" width="400" height="254">


### Step 3 - Clean the scanned 3D object in Blender
For WebXR applications, it is important that the application is not too big so that it loads fast and runs smoothly. Therefore, it is a good idea to delete unnecessary data points from the scanned 3D object.

#### Note
See this [page](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html) to learn how to navigate the 3D scene in Blender.

#### Create new Blender project
* Download the scanned 3D object from Step 1 to your Computer.
* Open Blender on your Computer.
* Create a new _"General"_ file.
* Click with the right mouse key on the default cube in the center and select _"Delete"_.
* Click on _"File"_ in the Topbar. Select _"Import"_. Select _"glTF 2.0 (.glb/.gltf)"_.
* Select your scanned 3D object and click on _"Import glTF 2.0"_.
<image src="https://github.com/user-attachments/assets/c38eab45-0755-41a6-b8a6-cef1798ec326">

#### Delete unnecessary vertices
* Ensure the object is selected in the scene, it should have an orange border. If not click on it.
* Switch from _"Object Mode"_ to _"Edit Mode"_ (top left corner).
* Select the area you want to delete (Hold left mouse key and drag over the area).
* Click right mouse key and select _"Delete Vertices"_.
<image src="https://github.com/user-attachments/assets/c4783a6d-c5f8-4c07-9fa6-adb41fdd8f23">

* Delete all unnecessary Vertices so that only the bird board remains.

#### Add Modifier
* To make the storage amount of the object even smaller we can add a Modifier.
* Ensure you are in "Object Mode".
* Click on the the small blue spanner symbol in the Properties Editor (on the right side).
* Click on _"Add Modifier"_, select _"Generate"_, select _"Decimate"_.
<image src="https://github.com/user-attachments/assets/d928f032-1b19-4969-b0ff-fa6578602714">

* Set the Ratio down, from 1.0 maybe to 0.5. See how the Face Count goes down.
* Click on the dropdown menu and select _"Apply"_.
<image src="https://github.com/user-attachments/assets/bcce4196-96fe-4de9-a432-7988c6cd8f56">

#### Export the object
* Click on _"File"_ in the Topbar. Select _"Export"_. Select _"glTF 2.0 (.glb/.gltf)"_.
<image src="https://github.com/user-attachments/assets/ffd281e8-e64a-4665-8720-bb2cf861b20a">

* Select a file destination for saving. Give your file an appropriate name like "Bird_board.glb". And click on _"Export glTF 2.0"_.


### Step 4 - Download 3D objects, Icons and mp3 birdsong
To create a relaxing forest scene we download appropriate free 3D objects such as tree, flower, mushroom, and bird from poly.pizza. Additionally we need some icons for the interaction and a mp3 birdsong file.

* Download the mp3 birdsong file from [Pixabay](https://pixabay.com/sound-effects/garden-birdsong-with-curlew-16937/).
* Download the pause and play icon from the following link list.
* Download the 3D objects from the following link list. By clicking on _"Download"_ and selecting _"Download GLB"_.
<img src="https://github.com/user-attachments/assets/e2ba5315-b32f-4a3b-a4bc-1a82848eda86">

#### Links to 3D objects and Icons
* [Play Icon](https://icons8.com/icons/set/audio-play)
* [Pause Icon](https://icons8.com/icons/set/audio-pause)
* [Mushroom](https://poly.pizza/m/f35tumnmt3N)
* [Flower](https://poly.pizza/m/dYQFgjU5Eqx)
* [Tree](https://poly.pizza/m/dNWh762PN-6)
* [Bird](https://poly.pizza/m/3rTjKefT184)

* You can also browse for other 3D object, icon, and sound files if you want.


### Step 5 - Create new 8thWall project.
8thWall is a pioneering company in the field of augmented reality, it is part of Niantic, the creators of Pokémon GO. They offer a powerful WebXR development platform that enables extended reality experiences directly in a web browser, without requiring users to install an app. Built with JavaScript and Three.js, it allows developers to create immersive XR applications that work across iOS, Android, desktop devices, and XR headsets. They also offer cloud-based hosting and easy deployment. In summer 2024 they released Niantic Studio a visual editor and web gaming engine which we will use for our project.

* Open [8thWall](https://www.8thwall.com/) in your Browser. Make sure you are signed in with your 8thWall Account.
* Click on _"Go to My Projects"_.
* Click on _"New Project"_.
* Fill in the form to create a new project.
<image src="https://github.com/user-attachments/assets/418a2816-b9a1-44e9-a08f-e912c7adb46c">

* Select _"Studio: Empty Project"_.
* Click on _"Clone Project"_.
* Now Niantic Studio opens.
<image src="https://github.com/user-attachments/assets/1dc28bdb-8910-40f1-b371-eb2d552e008d">

* Right click on _"Box"_ in the Hierarchy and select _"Delete"_.

#### Overview Niantic Studio
<image src="https://github.com/user-attachments/assets/e37fff0c-ea7f-4d06-bf01-5f7c3b3fe392">

#### Navigate Scene
<image src="https://github.com/user-attachments/assets/c7f9c219-9776-4eb7-bb24-094a4b8206bd">


### Step 6 - Upload 3D objects, photo, and mp3 file
* Click on the _"+"_ Button in the Assets area.
* Select _"Upload..."_.
* Select all the 3D objects, the photo (from step 2) and the mp3 file and click on _"open"_ in your File Explorer.


### Step 7 - Compose the forest scene
Now, we have everything we need to put together our application.

#### Camera
* Select the "Camera" in the Hierarchy.  
* In the Inspector set the Camera Type on "World", Mobile "AR", and Desktop "Disabled".
* Set the Rotation X value on 15.
<image src="https://github.com/user-attachments/assets/1918dcee-5c4c-4b01-9e37-5ad83435b884">

#### Auxiliary plane for the ground
* Click on _"+"_ Button in the Hierarchy.
* Select _"Plane"_.
* Set the X, Y, Z Scale values on 30 in the Inspector.

#### Bird Board
* Drag and drop the bird board 3D object from Assets into the Hierarchy.
* Set X, Y, Z Scale on 3 in the Inspector.
* Set Y Position around -1,9, so that the object stands on the ground.
* Set Z Position around -0,8.
* Set Y Rotation on -8.
* Note that these values might be different depending on your scanned object. Try to place your object in the center of the scene.
* Click on _"Build"_ in the Launch Toolbar.
* Click on _"Play"_ in the Launch Toolbar to open the Simulator.
<image src="https://github.com/user-attachments/assets/68c4412e-1754-4915-8d8e-8fb833ce2c11">

#### Photo
* Click on _"+"_ Button in the Hierarchy.
* Select _"Plane"_.
* Right click on the Plane in the Hierarchy, select _"Rename"_ and type "Photo".
* Set X Rotation on 0.
* Place and scale the Plane so that it covers the photo area of the bird board.
* You can use the Inspector or switch between "Translate" and "Scale" Tools in the Viewport.
* In the Inspector under Standard Material click on the image symbol in the Color row and select the uploaded photo.
* Drag the Photo object into the Bird board object in the Hierarchy, so that you can move the objects together if needed.
<image src="https://github.com/user-attachments/assets/5f7e741d-0408-4e09-9538-5b73fbcb8825">

#### Other 3D Objects
* Drag and drop the other 3D objects such as flower, mushroom, and tree from Assets into the Hierarchy.
* Place, rotate, and scale the objects appropriately.
* Place the bird, so that it is standing on a branch of the tree.
* Drag the bird object into the tree object in the Hierarchy, so that you can move the objects together if needed.
* You can duplicate the objects if you want more objects for your forest scene (right click on object in the Hierarchy, select _"Duplicate"_, move the new object in the Viewport).
* After placing all the objects you can delete the auxiliary plane in the Hierarchy.
* Click _"Build"_ and inspect your scene in the Simulator.
<image src="https://github.com/user-attachments/assets/ff374261-42e6-4217-835c-99005e4976f3">


### Step 8 - Include interactive audio
We also want to include audio to our application.

#### Add audio 
* Select the Bird object in the Hierarchy.
* Click on _"New Component"_ in the Inspector and select _"Audio"_.
* Under Audio set your uploaded mp3 file as Source in the Inspector.
* Select the checkbox for "Loop" so the audio continues to play. 
* Select the checkbox for "Positional" so the audio comes from the bird object.

#### Add UI Element
* Click on _"+"_ button in the Hierarchy.
* Select _"UI Element"_.
* Place the UI Element under your Photo object in the Hierarchy.
* Place the UI Element in front of your Photo object in the Viewport.

#### Add interaction component
* Click on the _"+"_ button in Assets.
* Select _"New file..."_ and _"Empty file..."_.
* Give your file a name like "interactiveAudio.ts".
* Your file should open automatically in the Code Editor.
* Copy and paste the following code into the file.

```javascript
import * as ecs from '@8thwall/ecs'

ecs.registerComponent({
  name: 'interactiveAudio',
  schema: {
    screenRef: ecs.eid,
    // @asset
    imagePlay: ecs.string,
    // @asset
    imagePause: ecs.string,
  },
  schemaDefaults: {
  },
  data: {
  },
  stateMachine: ({world, eid, schemaAttribute}) => {
    ecs.defineState('on')
      .onEnter(() => {
        ecs.Audio.mutate(world, eid, (cursor) => {
          cursor.paused = false
        })
        ecs.Ui.mutate(world, schemaAttribute.get(eid).screenRef, (cursor) => {
          cursor.image = schemaAttribute.get(eid).imagePause
        })
      })
      .onEvent(
        ecs.input.SCREEN_TOUCH_START,
        'off',
        {
          target: schemaAttribute.get(eid).screenRef,
        }
      )
      .initial()
    ecs.defineState('off')
      .onEnter(() => {
        ecs.Audio.mutate(world, eid, (cursor) => {
          cursor.paused = true
        })
        ecs.Ui.mutate(world, schemaAttribute.get(eid).screenRef, (cursor) => {
          cursor.image = schemaAttribute.get(eid).imagePlay
        })
      })
      .onEvent(
        ecs.input.SCREEN_TOUCH_START,
        'on',
        {
          target: schemaAttribute.get(eid).screenRef,
        }
      )
  },
  add: (world, component) => {
  },
  tick: (world, component) => {
  },
  remove: (world, component) => {
  },
})
```

#### Add component to bird object
* Select your bird object in the Hierarchy.
* Click on _"+ New Component"_ in the Inspector.
* Select _"Custom Components"_, select your created component.
* Set the UI Element for "Screen Ref".
* Set the play.png for "Image Play".
* Set the pause.png for "Image Pause".

#### Testing in the Simulator
* Click on _"Build"_ and refresh the Simulator.
* Now, you should hear the birdsong.
* You can pause it by clicking on the pause icon in front of the bird board.
* Then you can click the play icon to hear the audio again.
<image src="https://github.com/user-attachments/assets/5467bfb2-e29d-4ed5-a05f-cd4d80cb8645">


### Step 9 - Publish the application
Now, we are ready to publish our application so we and others can try it out.

* Click on _"Land"_ in the Launch Toolbar.
* Write a Message for landing such as "created forest scene".
* Click on _"Land Files + Publish"_.
<image src="https://github.com/user-attachments/assets/7deb56cf-824c-4e2c-93a9-c829770a6a9e">

* You might want to set a Cover Image for your application.
* Click on _"Done!"_.
<image src ="https://github.com/user-attachments/assets/1c7a783f-0abe-4278-9dc2-6b5a1b73a8ea">


### Step 10 - Try out your application
Congratulations for coming so far. Now we harvest the fruits of our hard work and try our the application.

#### Smartphone
* In Niantic Studio click on the burger menu button (top right corner).
* Select _"My Projects"_.
* Click on your created project.
* On the project overview page scan the QR code with your smartphone camera to open the application on your smartphone.
<image src="https://github.com/user-attachments/assets/4ae14bd4-6b29-4755-91fc-650ae3c8fae5">

* Allow camera and motion sensor use when prompted.
* Now your application should load and you can augment your environment with a relaxing forest scene. 

#### Mixed Reality Headset
If you have a mixed reality headset such as Meta Quest 3 you can also use it for the application.

* Turn on your headset and put it on.
* Open the Browser and navigate to 8thwall.com.
* Sign in to your account.
* Go to your Project and select the created project.
* Click on the link for your project.
* The experience opens, click on _"Enter AR"_.
* Now you should be in the forest scene.

***

I hope you enjoyed creating this little Augmented Reality experience and got exited to try out more spatial computing recipes. You can be proud of yourself. Maybe show the application to some of your friends.