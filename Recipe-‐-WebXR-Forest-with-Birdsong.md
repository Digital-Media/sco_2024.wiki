<image>
This recipe shows you how to set up a Web Extended Reality (WebXR) application where the user augments their environment with a relaxing forest with calming birdsong. 

***

## Ingredients
* [8thWall Studio](https://www.8thwall.com/) - web based game engine
* [Scaniverse](https://scaniverse.com/) - mobile App
* [Blender](https://www.blender.org) - desktop application
* [poly.pizza](https://poly.pizza/) - web page
* Computer - Hardware
* Smartphone - Hardware
* (optional) Mixed-Reality-Headset like Meta Quest 3 - Hardware

## Setup
1. Create a free profile at [8thWall](https://www.8thwall.com/)
2. Get the [Scaniverse App](https://scaniverse.com/) from the App Store on your Smartphone
3. Download and install [Blender](https://www.blender.org/download/) on your Computer

## Instructions
### Step 1 - Scan the bird board
In the application the user stands in front of a bird board in the forest. To create a realistic 3d model of a bird board we are scanning a real object with Niantic's Scaniverse app. In the park of the town Hagenberg im Mühlkreis in Upperaustria stands a perfect bird board for our use case. Maybe you also have a similar one near you. If not you can also scan other appropriate objects for our scene such as a bush or a bench.

* Stand in front of the object you want to scan.
* Open the Scaniverse mobile app on your smartphone.
* Tab on the _"+"_ Button at the bottom of your screen.
* Select _"Mesh"_ (a digital representation of the object's surface made up of millions of rigidly defined and colored triangles)
* Select _"Large Object / Area"_.
* Now your camera should be activated. To start the scanning process tab on the _red circle_ at the bottom.
* Walk slowly around the object. Make sure you always hold your phone so that the object is in the middle of the camera view.
* Walk at least two times around the object to collect enough data and capture it from multiple angles. 
* To stop the scanning process tap the_ red circle_ again.
* Select the Processing Mode _"Detail"_.
* The data processing starts. It might take a couple of minutes to create the mesh. Keep the app open while processing.
* _"Save"_ your mesh.
* Tab on _"Share"_ at the bottom right corner. 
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

* Download the scanned 3D object from Step 1 to your Computer.
* Open Blender on your Computer.
* Create a new _"General"_ file.
* Click with the right mouse key on the cube in the center and select _"Delete"_.
* Click on _"File"_ in the Topbar. Select _"Import"_. Select _"glTF 2.0 (.glb/.gltf)"_.
* Select your scanned 3D object and click on _"Import glTF 2.0"_.
* Switch from _"Object Mode"_ to _"Edit Mode"_ (top left corner).
* Select the area you want to delete (Hold left mouse key and drag over the area).
* Click right mouse key and select _"Delete Vertices"_.
* Delete all unnecessary Vertices.
* Click on _"File"_ in the Topbar. Select _"Export"_. Select _"glTF 2.0 (.glb/.gltf)"_.
* Select a file destination for saving. Give your file an appropriate name like "Bird_board.glb". And click on _"Export glTF 2.0"_.

### Step 4 - Download 3D objects and mp3 birdsong
To create a relaxing forest scene we download appropriate free 3D objects such as tree, flower, mushroom, and bird from poly.pizza. Additionally we need a mp3 birdsong file.

* Download the mp3 birdsong file from [Pixabay](https://pixabay.com/sound-effects/garden-birdsong-with-curlew-16937/).
* Download the 3D objects from the following links. By clicking on _"Download"_ and selecting _"Download GLB"_.
<img src="https://github.com/user-attachments/assets/e2ba5315-b32f-4a3b-a4bc-1a82848eda86">

#### Links to 3D objects
* [Mushroom](https://poly.pizza/m/f35tumnmt3N)
* [Flower](https://poly.pizza/m/dYQFgjU5Eqx)
* [Tree](https://poly.pizza/m/dNWh762PN-6)
* [Bird](https://poly.pizza/m/3rTjKefT184)

* You can also browse for other 3D object and sound files if you want.

### Step 5 - Create new 8thWall project.


* Open [8thWall](https://www.8thwall.com/) in your Browser. Make sure you are signed in with your 8thWall Account.
* Click on "Go to My Projects".
* Click on "New Project".
* Fill in the form to create a new project
<image src="https://github.com/user-attachments/assets/418a2816-b9a1-44e9-a08f-e912c7adb46c">


