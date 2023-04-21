NOTE: This wiki page is a work-in-progress. Incomplete pages will link back to this guide

# == Importing model from Blender to Game Maker ==

The purpose of this guide is to show the minimum effort needed to get a model from Blender showing up in a Game Maker project using DmrVBM.  
This does NOT go into detail about the features of DmrVBM. See the other pages on the wiki for more information on the [Blender Addon]() or [GMS Package]().

## Game Maker - Create Project
- Create a new Game Maker Project.

![New GMS Project](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_newproject.gif)

- Create an Object and place it in the default room.

![New Object](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_object.gif)

- Import the DmrVBM package.

![Import Package](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_importvbm.gif)

## Blender - Load Addon and Export Model
- In Blender, open a file with your desired model. Preferably one with vertex colors since it's the easiest to display.
	- Textured models require a small bit more work to display. See [Tutorial 5]()
- Import DmrBlender_VBM addon.
	- Preferences > Add-ons > Install
	- Select DmrBlender_VBM.zip and click Install
	- Click "Save Preferences" with the hamburger menu on the bottom-left
- For extra debugging info, on the menu bar go to Window > Toggle System Console
	- On MacOS, Blender has to be run from the terminal to see console output.
  
![Import Addon](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_addon.gif)

- In Scene properties, create a new Vertex Format with the `+` button in the `VBM Vertex Formats` panel under `VBM Export`
- Name the new format "Color"
- Click `Refresh Property Lists` to read valid strings for layer fields.
	- The default format generated is the one that Game Maker's default shader uses.

![Define Format](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_format.gif)

- In the 3D view or Outliner, select all objects that are part of your model.
- Press the `Export VBM` button under Properties > `VBM Export`
- Make sure your newly created format is active in the "Format" section.
- In the dialog, navigate to your Game Maker Project's datafiles folder and save your model as "model.vbm"
    - An message will appear at the bottom of the window when the export is complete

![Export VBM](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_export.gif)

### Game Maker - Load Model and Render to Screen
- Back to Game Maker, in the object's Create event, load your saved vbm file:
```
vbm = new VBMData();	// Initializes new vbm struct
OpenVBM(vbm, "model.vbm");	// Reads vbm data from file
```
- Define projection and view matrices in the Create event too:
```
matproj = matrix_build_projection_perspective_fov(
	50,	// Field of View
	window_get_width()/window_get_height(),	// Pixel Aspect ratio. Dictates how tall drawn pixels are
	1,	// Geometry BELOW this distance from the camera will not be drawn.
	1000	// Geometry ABOVE this distance from the camera will not be drawn
	);

// Appropriate location differs per model size. Feel free to adjust
matview = matrix_build_lookat(
	0, -20, 10,	// Camera Location
	0, 0, 0,	// Camera Direction Target. Where to look.
	0, 0, 1		// Camera Up Vector
	);
```

- In the Draw Event, set the projection and view matrices and submit your vbm.
```
matrix_set(matrix_projection, matproj);	// View > Screen
matrix_set(matrix_view, matview);	// World > View

vbm.Submit();	// Draw Model

```
![Object Events](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents.png)

- Run the game with `F5` or the `Play` button.
	- If you see *something* drawn on your screen, you're on track

![First Run](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_firstrun.png)

Game Maker's default GPU settings are designed for drawing sprites, so some changes are needed to fit 3D drawing purposes.
- Add this to the start of the Draw event:
```
gpu_push_state();	// Save current GPU state
gpu_set_zwriteenable(true);	// Enable writing to the depth buffer
gpu_set_ztestenable(true);	// Sort fragments using depth buffer
gpu_set_cullmode(cull_clockwise);	// Only draw front-facing triangles
```
- Add this to the end of the Draw event:
```
gpu_pop_state();	// Restore last saved GPU state
```
![Object Events 2](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_drawevent2.png)

- Run the game with `F5` or the `Play` button.
	- Your model should be visible, but mirrored.

![GPU Render](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_gpu.png)

- Game Maker works with a -Y Up coordinate system, which makes sense for 2D, but doesn't help for 3D.
- For this guide's purposes, we can fix this by negating the aspect ratio for the projection matrix:
```
matproj = matrix_build_projection_perspective_fov(
	50,	// Field of View
	-window_get_width()/window_get_height(),	// Pixel Aspect ratio. Dictates how tall drawn pixels are. Negative for y-flip
	1,	// Geometry BELOW this distance from the camera will not be drawn.
	1000	// Geometry ABOVE this distance from the camera will not be drawn
	);
```

![Y-Flip](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_yflip.png)

We can transform the model by changing the world matrix:
- In the Create event, add this line:
```
matwrld = matrix_build_identity();
```
- Add a Step event to the object and insert this block:
```
// Rotate model using program's time value
matwrld = matrix_build(
	0, 0, 0,
	0, 0, current_time / 30,
	1, 1, 1
);
```
- In the Draw event, add this line before submitting the model:
```
matrix_set(matrix_world, matwrld);	// Model -> World
```
- And finally, add this line at the end of the Draw event, when all 3D rendering is complete:
```
matrix_set(matrix_projection, camera_get_proj_mat(view_camera[view_current]));	// Reset projection
matrix_set(matrix_view, camera_get_view_mat(view_camera[view_current]));	// Reset view
matrix_set(matrix_world, matrix_build_identity());	// Reset matrix for application surface drawing
```

![Object Events 3](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents2.png)

- Running the game now should look more like what was exported in Blender.

![Correct Run](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_rotation.gif)

At this point, with a little bit of surface level linear algebra and trig along with sprite billboarding, you can start making your own DOOM clone, or retro RPG focused around monsters that can (theoretically) fit in your pocket. "Pouch-Mon", maybe.
- Note that all of Game Maker's trigonometry functions (sine, cosine, matrix_build, etc.) calculate results with a -Y up coordinate system, as the origin of a room in GMS is at the top left.
	- The Mat4 functions as part of the DmrVBM package calculates results with a +Y up coordinate system.

If you have rigged models with an animation to demo, see below.
# == Importing Animations From Blender to Game Maker ==



