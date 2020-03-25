First off let's get familiar with the keyboard controls.

# Keyboard Controls

* **WASD** Moves you Forwards, Left, Backwards, and Right.

* **Q** moves you Up.

* **E** moves you Down.

Before we get into how to Rotate the Camera let's get familiar with the interface.

# The Interface
![interface.png](https://i.imgur.com/ChHrC6l.png)

* **Create Objects** Clicking this opens a menu to create objects.

* **Save** This begins the process of Saving your work as a Shapeshift 2 Model (S2M) file.

* **Load/Open** This opens an already saved S2M file

* **Info** This opens the Splash Screen to allow you to check for updates and so on.

* **Export** This exports your work as a Shapeshift Exported Model (STEM) file.

* **Import Textures** Import Textures from a Texture Set.

* **Show Options** This shows options you can toggle for performance and visual bug purposes.

* **Rotate Camera** Move your mouse over this, then Hold down the Left Mouse Button to Rotate the Camera. Right Click to Lock rotation to left and right, Right Click again to Lock rotation to up and down Right click once again to return it to normal. Hold shift and Right Click to reset the up and down rotation.

* **Deselect** Deselects currently selected objects.

* **Delete** Deletes/Removes/Destroys Currently Selected Objects.

To rotate the Camera, Move your mouse over the _**Rotate Camera**_ Icon, then Click and Hold Down the Left Mouse Button (LMB) and move your mouse to begin rotating the camera.

# Creating a Triangle and Quad

Click on the **Create Objects** Icon, a Menu should appear that looks like this.

![Create Objects Menu](https://i.imgur.com/S64NrDi.png)

Click on _Create Point_

Points are Locations where Polygons (Triangles and Quads) will build themselves around. These are the foundation for building Polygons in Shapeshift.

You'll need to Create 3 of them. Move your camera around a bit before creating another one to avoid creating points in the same locations.

Once you have 3 Points, they should be automatically selected (indicated by a Red or Green color)

If they are white, you will need to select them. **Hold down the Shift key** on your keyboard and **click on Each of them until they are all selected** (the point you have just selected will be Green, the other two will be Red).

Once they are selected, you can click "Create Tri", after that your Triangle should be created. It should look something like this:

![Triangle](https://i.imgur.com/99Qm1Nc.png)

**To create a Quad** follow the same steps except create a Fourth point. Quads are Four Pointed Shapes like Rectangles and Squares. After you have four points and they are selected, click "Create Quad" and your Quad should be created.

It will look something like this:

![Quad](https://i.imgur.com/JZWzf7o.png)

# Selecting a Shape (Tri/Quad/Box/Sphere/Cylinder)

Selecting these is different to selecting a Point. To select one of these press "**Spacebar**" and you'll **fire out a "Selector Projectile"**. To **destroy this object without selecting anything press Spacebar before it collides with a Shape**. When it collides with a shape it will select it.

Other shapes are more Straight Forward, You do not need to create points for them.

# More Interface
## Points

You may have noticed when you select a Point there are new parts of the Interface that Appear.

![Interface](https://i.imgur.com/QbivgoS.png)

* X Drag

This is where you move the Object Selected on the X Axis. Click, Hold LMB and Drag the Mouse Up and Down to move the object.
* X Input Box

This is where you input a specific coordinate to move the object to.
* X Input Apply

Clicking This Applies the value from the Input Box to the selected object.

Y and Z are the same except it's for Y and Z instead of X.

## Tris/Quads

Selecting a Tri or Quad (Polygon) you'll notice a different Interface.

![Polygon Interface](https://i.imgur.com/vkqsiZ2.png)

* Tag

This is for use within Games. If you are making a map for a game check with the Developer or their Documentation on how these are used within their game if they allow custom maps.
* Collision Type

This is the Type of Collision this Object uses (Empty = no Collision, Obstacle = Stops you completely, Slope = Allows you to move on it unless it is too steep.)
* Subtract from Texture ID

Subtracts 1 from the Texture ID (goes to the previous texture in the index)
* Add to Texture ID

Adds 1 to the Texture ID (goes to next texture in the index)
* Texture ID

Displays the ID of the Current Texture.
* Texture Input Box

Input to Specify a specific numeric texture.
* Apply Tex. Input Box

Applies the value in the Texture Input Box to the Texture ID
* Select Polygon Points

Buttons that allow you to select one of the Polygon's Points (Point 4 only exists for Quads)
* Cycle Texture Points

This Cycles the Texture points around within the Polygon essentially Rotating the Texture. Point 1 becomes Point 2, Point 2 becomes Point 3, Point 3 becomes Point 1 (If it's a Tri), Point 3 becomes Point 4 (if it's a Quad), and Point 4 becomes Point 1 (if it's a Quad).

## Box/Sphere/Cylinder

Non-Polygon Shapes have a Interface Combination of Points and Polys with some additions
![Shapes](https://i.imgur.com/WDv7d0F.png)
* Parameter Type

This Changes what Parameter the X, Y and Z Drag and Input Boxes edit. (Position, Rotation, Size)
(Boxes use X, Y and Z for Size. Spheres only use X for Size. Cylinders only use X and Z for Size.)

# Tags

To Edit Tags Click on the Tag Icon and a popup window will show up, allowing you to input a tag. Click the Apply button and the Tag will be applied to the Object. Tags are intended for use within Games as they allow you to input custom data specific to your own games needs like creating a sphere, giving it a name of an enemy, checking if there are shapes with that tag and replacing them with the enemies.

# Saving & Loading

Saving & Loading is Really Simple. To Save, you click the Save Icon, the program will then begin compiling the save data and then you will be prompted to save the file. Save files will always have .S2M applied to the end, you cannot change this. Loading you are prompted to open a file. You can only load .S2M files in Shapeshift. Once you select a .S2M file it will load the file and begin working on the saved objects.

# Exporting

Shapeshift Exported Model (STEM) Files are Game Ready Model Files for use within P3D Games. These do not any data for Points, instead they only contain shapes (Tris, Quads, Boxes, Spheres, and Cylinders), Coordinates for the points are stored within the Shape data (much like how P3D already handles this).