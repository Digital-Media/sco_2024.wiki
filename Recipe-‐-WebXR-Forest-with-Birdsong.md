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
* Tab on the "+" Button at the bottom of your screen.
* Select "Mesh" (a digital representation of the object's surface made up of millions of rigidly defined and colored triangles)
* Select "Large Object / Area".
* Now your camera should be activated. To start the scanning process tab on the red circle at the bottom.
* Walk slowly around the object. Make sure you always hold your phone so that the object is in the middle of the camera view.
* Walk at least two times around the object to collect enough data and capture it from multiple angles. 
* To stop the scanning process tap the red circle again.
* Select the Processing Mode "Detail".
* The data processing starts. It might take a couple of minutes to create the mesh. Keep the app open while processing.
* "Save" your mesh.
* Tab on "Share" at the bottom right corner. 
* Select "Export Model".
* Select "GLB"
* Choose your favorite sharing option so that we can use the GLB object on the computer. I upload it to Google Drive and download the object on my computer.

### Step 2 - Take a picture of the bird board
Since the scanned 3d object has some holes in the center due to too little contrast. We will place a picture in front of this area of the bird board. If you scanned something else you can skip this step.

* Stand in front of the bird board (closer than before).
* Take a picture of the bird board with your mobile camera.
* See the image below for dimensions.
* Share the image so that we can you it on the computer.
<img src="https://github.com/user-attachments/assets/9ee1b660-0a91-4ae0-94dc-e77c49ff9d22" width="400" height="254">

### Step 3 - Clean the scanned 3d object in Blender
 
