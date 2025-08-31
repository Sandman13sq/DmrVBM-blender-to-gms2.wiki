NOTE: This wiki page is a work-in-progress. Incomplete pages will link back to this guide

# == Importing model from Blender to Game Maker ==

Quick Start guide for DmrVBM v1.5.  

The purpose of this guide is to show the minimum effort needed to get a model from Blender showing up in a Game Maker project using DmrVBM.  

For other tutorials, load the `vbm_tutorials` project into Game Maker and peruse the tutorial objects' code.

## Game Maker - Create Project
- Create a new Game Maker Project.

![New GMS Project](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_newgame.gif)

- Create an Object and place it in the default room.

![New Object](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_object.gif)

- Import the DmrVBM package. 
	- Tools > Import Local Package 
	- Navigate to extracted folder and select DmrVBM_GameMaker.yymps 
	- Click `Add All`, then `Import` 
		- Re-importing the package will show an extra menu for overwriting scripts. 
		- Click `Replace All`, then `Import` 

![Import Package](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_importvbm.gif)

## Blender - Load Addon and Export Model
- In Blender, open a file with your desired model.

- Import DmrVBM_Blender addon.
	- Preferences > Add-ons > Install
	- Select DmrVBM_Blender.zip and click Install (**Do not unzip!**)
	- Click "Save Preferences" with the hamburger menu on the bottom-left

- For extra debugging info, on the menu bar go to Window > Toggle System Console
	- On MacOS and Linux, Blender has to be run from the terminal to see console output.
  
![Import Addon](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_addon.gif)

- DmrVBM v1.5 is designed to be collection-based, where each collection can be marked as files or used as groups.
- Select the collection containing the model and mark it for export.
- Set the data path of the Blender file to the Game Maker project's datafiles folder.
- Click the `Export Model` button to export the model with the given collection name
   - The filename can be changed with the string field under the Collection tab.
   - Export data is cached when composing data, so repeat exports with the same settings and geometry will complete in less time.

![Export VBM](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_export.gif)

## Game Maker - Load Model and Render to Screen
- Back to Game Maker, in the object's Create event, load your saved vbm file:
```
model = VBM_Model_Create();		// Initialize model data
VBM_Model_Open(model, "ChrPoppie.vbm");		// Reads vbm data from file into model
```
- Define projection view, and world matrices in the Create event too:
```
matproj = matrix_build_projection_perspective_fov(
	50,	// Field of View
	window_get_width()/window_get_height(),	// Pixel Aspect ratio. Controls rendered pixel height
	0.2,	// Geometry BELOW this distance from the camera will not be drawn.
	100	// Geometry ABOVE this distance from the camera will not be drawn
);

// Appropriate location differs per model size. Feel free to adjust
matview = matrix_build_lookat(
	0, -3, 1,	// Camera Location. Where the camera is looking *FROM*
	0, 0, 1,	// Camera Target Location. What the camera is looking *TO*
	0, 0, 1		// Camera Up Vector. Where the "head" of the camera is pointing *UP*
);

matwrld = matrix_build_identity();	// Matrix to transform model vertices
```

- In the Draw Event, set the projection and view matrices and submit your vbm.
```
matrix_set(matrix_projection, matproj);	// View > Screen
matrix_set(matrix_view, matview);	// World > View

VBM_Model_Submit(model, matwrld);	// Render model
```
![Object Events](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents.png)

- Run the game with `F5` or the `Play` button.
	- If you see *something* drawn on your screen, you're on track

![First Run](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_firstrun.png)

## Game Maker - Initial Troubleshooting

Game Maker's default GPU settings are designed for drawing sprites, so some changes are needed to fit 3D drawing purposes.
- In the Create event, negate the aspect ratio of the projection matrix:
    - Game Maker's matrix functions work with a -Y Up coordinate system, which makes sense for 2D, but doesn't help for 3D.
    - This correction is necessary on Windows devices but may not be for others.
```
matproj = matrix_build_projection_perspective_fov(
	50,	// Field of View
	-window_get_width()/window_get_height(),	// Pixel Aspect ratio. Negated for 3D
	0.2,	// Geometry BELOW this distance from the camera will not be drawn.
	100	// Geometry ABOVE this distance from the camera will not be drawn
);
```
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
![Object Events 2](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents2.png)

- Run the game with `F5` or the `Play` button.
	- The model should now render with correct geometry.

![GPU Render](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_gpu.png)

The Blender addon defaults to the active color attribute on export if no layer name is given.  
In this model's case, the vertex color values are used to control lighting, not for visuals, which results in the purple-ish colors.
- If the model's color layer is wrong, specify the layer under the `CLL` tab in Blender and export the model again.
    - The exporter will write the default color defined next to the layer name if the layer is not found.
    - Use a string that is *known* not to exist to force use of the default color (which was needed for this model's case)

- Run the game with `F5` or the `Play` button.
	- The model should now render with correct colors (if it wasn't already doing so.)

![GPU Render](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_colorlayer.png)

The world matrix can be updated in the Step event to move the model.
- Add a Step event and place this code in it to rotate the model:
```
matwrld = matrix_build(
	0, 0, 0,
	0, 0, current_time / 30,
	1, 1, 1
);
```

Once 3D rendering is complete, the room matrices must be re-applied for rendering sprites and UI.
- Add this to the end of the Draw event, after all models have been rendered:
```
matrix_set(matrix_projection, camera_get_proj_mat(view_camera[view_current]));	// Reset projection
matrix_set(matrix_view, camera_get_view_mat(view_camera[view_current]));	// Reset view
matrix_set(matrix_world, matrix_build_identity());	// Reset matrix for application surface drawing
```

![Object Events 3](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents3.png)

- Running the game now should look as expected:

![Correct Run](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_rotation.gif)

If you have rigged models with an animation to demo, see below.

## Blender - Exporting Models with Animations

- To export models with skeletal animations, they must be rigged beforehand
	- DmrVBM's soft bone limit is 200 (up from 192). This can be adjusted by changing the `VBM_BONELIMIT` macro in the `scr_dmrvbm` script to a different value.
- Under the `ANI` tab in the DmrVBM panel, add actions by setting the rig's current action and pushing it to the action list.
- To export bone indices and weights, the format must be updated to include them.
	- Enable the `Bone` and `Weight` attributes under the `CLL` DmrVBM tab.

![Set Animation](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-blender_exportanim.gif)

## Game Maker - Drawing Models with Animations

With an attribute format that differs from Game Maker's native format, a new shader is needed to draw the model.
- Create a new shader in the Game Maker project, and copy the below shader code to the Vertex shader (.vsh). Fragment shader (.fsh) can be left alone

```
//
//	Not-so-simple skinned vertex shader
//
attribute vec3 in_Position;                  // (x,y,z)
attribute vec4 in_Colour;                    // (r,g,b,a)
attribute vec2 in_TextureCoord;              // (u,v)
attribute vec4 in_Bone;		// (b0,b1,b2,b3)
attribute vec4 in_Weight;	// (w0,w1,w2,w3)

varying vec2 v_vTexcoord;
varying vec4 v_vColour;

uniform mat4 u_bonetransforms[200];	// Passed in via shader_set_uniform_matrix_array()

void main()
{
    vec4 object_space_pos = vec4( in_Position.x, in_Position.y, in_Position.z, 1.0);
	
	// Compose transform matrix out of weighted bone transforms
	mat4 m = mat4(0.0);
	for (int i = 0; i < 4; i++)
	{
		m += u_bonetransforms[ int(in_Bone[i]) ] * in_Weight[i];
	}
	
	object_space_pos = m * object_space_pos; // Update vertex position
	
    gl_Position = gm_Matrices[MATRIX_WORLD_VIEW_PROJECTION] * object_space_pos;
    
    v_vColour = in_Colour;
    v_vTexcoord = in_TextureCoord;
}
```

- In the object's Create Event, add these lines after loading the model:
    - NOTE: The size of the matrix array sent to the shader (the skinning array) MUST be less than or equal to the size of the uniform matrix array in the shader. If more values are sent than expected, the game will crash due to a memory access violation and not provide an error popup.
```
bone_transforms = vbm_transform_identity_array_1d(VBM_BONELIMIT);	// Transforms are sampled from animation
bone_matrices = vbm_mat4_identity_array_1d(VBM_BONELIMIT);	// Model-Space Matrices for each bone
bone_skinning = vbm_mat4_identity_array_1d(VBM_BONELIMIT);	// Vertex-Space Matrices to send to shader	
u_bonetransforms = shader_get_uniform(Shader1, "u_bonetransforms");	// Uniform handle for shader
animation_frame = 0;		// Incremented every frame
```

- In the Step Event, add these lines to evaluate the animation:
```
// Rotate model using program's time value
var _animation = VBM_Model_GetAnimation(model, 0);
VBM_Model_EvaluateAnimationTransforms(model, _animation, animation_frame, bone_transforms);
VBM_Model_EvaluateTransformMatrices(model, bone_transforms, bone_matrices);
VBM_Model_EvaluateSkinningMatrices(model, bone_matrices, bone_skinning);
animation_frame += 1.0;
```

- And finally, replace the `VBM_Model_Submit()` line with this block:
```
shader_set(Shader1);	// Set active shader to bone shader
shader_set_uniform_matrix_array(u_bonetransforms, VBM_Animator_GetMat4FinalArray(animator));	// Sets uniform for shader

VBM_Model_Submit(vbm, VBM_SUBMIT_TEXNONE);	// Draw Model

shader_reset();	// Reset to Native GM shader
```

![Object Events 4](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_objectevents4.png)

![Vertex Shader Code](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-gms_shader.png)

- Run the game

![Animation](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/quickstart/quickstart-run_animation.gif)

---

# Game Maker Code
## Object Events
* Create Event
```
/// @desc Initialize Variables

model = VBM_Model_Create();		// Initialize model data
VBM_Model_Open(model, "ChrPoppie.vbm");		// Reads vbm data from file into model

bone_transforms = vbm_transform_identity_array_1d(VBM_BONELIMIT);	// Transforms are sampled from animation
bone_matrices = vbm_mat4_identity_array_1d(VBM_BONELIMIT);	// Model-Space Matrices for each bone
bone_skinning = vbm_mat4_identity_array_1d(VBM_BONELIMIT);	// Vertex-Space Matrices to send to shader	
u_bonetransforms = shader_get_uniform(Shader1, "u_bonetransforms");	// Uniform handle for shader
animation_frame = 0;		// Incremented every frame

matproj = matrix_build_projection_perspective_fov(
	50,	// Field of View
	-window_get_width()/window_get_height(),	// Pixel Aspect ratio. Negated for 3D
	0.2,	// Geometry BELOW this distance from the camera will not be drawn.
	100	// Geometry ABOVE this distance from the camera will not be drawn
);

// Appropriate location differs per model size. Feel free to adjust
matview = matrix_build_lookat(
	0, -3, 1,	// Camera Location. Where the camera is looking *FROM*
	0, 0, 1,	// Camera Target Location. What the camera is looking *TO*
	0, 0, 1		// Camera Up Vector. Where the "head" of the camera is pointing *UP*
);

matwrld = matrix_build_identity();	// Matrix to transform model vertices
```

* Step Event
```
/// @desc Rotate Model

// Rotate model using program's time value
matwrld = matrix_build(
	0, 0, 0,
	0, 0, current_time / 30,
	1, 1, 1
);

var _animation = VBM_Model_GetAnimation(model, 0);
VBM_Model_EvaluateAnimationTransforms(model, _animation, animation_frame, bone_transforms);
VBM_Model_EvaluateTransformMatrices(model, bone_transforms, bone_matrices);
VBM_Model_EvaluateSkinningMatrices(model, bone_matrices, bone_skinning);
animation_frame += 1.0;
```

* Draw Event
```
/// @desc Render model

gpu_push_state();	// Save current GPU state
gpu_set_zwriteenable(true);	// Enable writing to the depth buffer
gpu_set_ztestenable(true);	// Sort fragments using depth buffer
gpu_set_cullmode(cull_clockwise);	// Only draw front-facing triangles

matrix_set(matrix_projection, matproj);	// View > Screen
matrix_set(matrix_view, matview);	// World > View

shader_set(Shader1);	// Set active shader to bone shader
shader_set_uniform_matrix_array(u_bonetransforms, bone_skinning);	// Send bone matrices for shader

VBM_Model_Submit(model, matwrld);	// Render model

shader_reset();	// Reset to native GM shader

gpu_pop_state();	// Restore last saved GPU state

matrix_set(matrix_projection, camera_get_proj_mat(view_camera[view_current]));	// Reset projection
matrix_set(matrix_view, camera_get_view_mat(view_camera[view_current]));	// Reset view
matrix_set(matrix_world, matrix_build_identity());	// Reset matrix for application surface drawing
```

* Vertex Shader 
```
//
//	Not-so-simple skinned vertex shader
//
attribute vec3 in_Position;                  // (x,y,z)
attribute vec4 in_Colour;                    // (r,g,b,a)
attribute vec2 in_TextureCoord;              // (u,v)
attribute vec4 in_Bone;		// (b0,b1,b2,b3)
attribute vec4 in_Weight;	// (w0,w1,w2,w3)

varying vec2 v_vTexcoord;
varying vec4 v_vColour;

uniform mat4 u_bonetransforms[200];	// Passed in via shader_set_uniform_matrix_array()

void main()
{
    vec4 object_space_pos = vec4( in_Position.x, in_Position.y, in_Position.z, 1.0);
	
	// Compose transform matrix out of weighted bone transforms
	mat4 m = mat4(0.0);
	for (int i = 0; i < 4; i++)
	{
		m += u_bonetransforms[ int(in_Bone[i]) ] * in_Weight[i];
	}
	
	object_space_pos = m * object_space_pos; // Update vertex position
	
    gl_Position = gm_Matrices[MATRIX_WORLD_VIEW_PROJECTION] * object_space_pos;
    
    v_vColour = in_Colour;
    v_vTexcoord = in_TextureCoord;
}

```



