# Blender Addon
- Install the addon through `Edit` > `Preferences` > `Add-ons` > `Install`
- Select the DmrBlender_VBM.zip file, install, and enable the addon.
- "Vertex Buffer Export" panel appears under Properties > Scene Properties
- `Export VB` exports objects as one single vertex buffer.
- `Export VBM` exports objects as multiple vertex buffers in one file along with armature data.
    - Both can do a `Batch Export` in the file dialog to export objects to multiple files by name.
- `Export TRK` exports action transform and matrix data for animations.
- Define your format in the file dialog before exporting.

### Vertex Attributes
- `Position` (3* Floats) - Positions of vertices in world space.
- `UVs` (2 Floats) - Texture coordinates of mesh loops.
- `Normal` (3 Floats) - Normals of mesh loops. Uses split normals if present.
- `Tangents` (3 Floats) - Tangents of mesh loops. Useful for normal mapping.
- `Bitangents` (3 Floats) - Bitangents of mesh loops. Useful for normal mapping.  
- `Color` (4* Floats) - Loop color values as floats. Order is RGBA.
- `Color Bytes` (4 Bytes = Size of 1 Float) - Loop color values as bytes. Order is RGBA.
- `Bone Indices` (4* Floats) - Corresponding bone indices for vertex groups as floats.
- `Bone Index Bytes` (4 Bytes = Size of 1 Float) - Corresponding bone indices for vertex groups as bytes.
- `Weights` (4* Floats) - Vertex weights set from vertex groups as floats.
- `Weight Bytes` (4 Bytes = Size of 1 Float) - Vertex weights set from vertex groups as bytes.
- `Vertex Group` (1 Float) - Vertex weights from named vertex group. A default value can be set for objects without the named group.

#### Notes
* For attributes `UVs` and `Color` the target layer can be set per attribute.
* For attributes `Position`, `Color`, `Bone Indices`, and `Weights` the number of floats to write can be adjusted.
    * For example, 2D models can ignore the z-coordinate by setting the `Position` attribute size to 2.
* Game Maker Studio 2's default shader uses `Position`, `Color Bytes`, and `UVs` as its vertex format.
* Game Maker Studio 2 y-coordinates for UVs are 1 for bottom, 0 for top compared to Blender's 0 for bottom, 1 for top.
    * The "Flip UVs" toggle under `== Show More Options ==` accounts for this.
* Game Maker Studio 2 uses a y-down coordinate system as opposed to Blender's y-up.
    * There are several ways to correct this, such as flipping the y-scale on export or via shaders in GMS2.

---

# Game Maker Studio 2
- Import the package through `Tools` > `Import Local Package`
- Select the DmrVBM.yymps file and open
- Use "Replace All" if re-loading the package

> **OpenVertexBuffer(*filename*, *format*, *freeze=true*)**  
- Returns vertex buffer from file, checking for compression first.

> **OpenVBM(*outvbm*, *filename*, *format=-1*, *freeze=true*)**  
- Populates given VBMData struct with data from file.

> **OpenTRK(*outtrk*, *filename*)**  
- Populates given TRKData struct with data from file.  

Loading Example:

	// Open Vertex Buffer
	vb_axis = OpenVertexBuffer("axis.vb", vbf_simple);

	// Open VBM
	vbm_curly = new VBMData();
	OpenVBM(vbm_curly, "curly_rigged.vbm", vbf_rigged);

	// Open TRK 
	trk = new TRKData();
	OpenTRK(trk, "wave.trk");

Animation Update Example:
	
	// Use pre-evaluated matrices
	if (evaluate_poses == False)
	{
		// Use matrices for given frame
		matpose = trk.framematrices[playbackposition*trk.framecount];
	}
	// Evaluate matrices on the fly
	else
	{
		localpose = Mat4Array(VBM_MATPOSEMAX);
		matpose = Mat4ArrayFlat(VBM_MATPOSEMAX);
	
		EvaluateAnimationTracks(
			trk,			// TRK data
			playbackposition,	// Position in animation ([0-1] range)
			TRK_Intrpl.linear,	// Type of interpolation for blending transforms
			vbm_curly.bonenames,	// Keys for mapping tracks to indices. 0 for index only
			localpose		// 2D Array of matrices to write local transforms to
			);
	
		CalculateAnimationPose(
			vbm_curly.bone_parentindices,		// Indices of parent bones for each bone
			vbm_curly.bone_localmatricies,		// Bind pose local matrices for each bone
			vbm_curly.bone_inversematricies,	// Inverse model matrices for each bone
			localpose,	// 2D Array of local transform matrices
			matpose		// 1D Flat Array of object space transform matrices to give to shader
			);
	}



Draw Example:

	// Draw single vertex buffer
	vertex_submit(vb_axis, pr_trianglelist, -1);
	
	// Set pose matrices
	shader_set_uniform_matrix_array(u_matpose, matpose);
	
	// Draw all buffers in VBM
	for (var i = 0; i < vbm_curly.vbcount; i++)
	{
		vbm_curly.SubmitVBIndex(i, pr_trianglelist, -1);
	}



# File Types
**.vb**
- Vertex buffer data. Can be compressed beforehand.  

**.vbm**
- A collection of vertex buffers with optional armature data  

**.trk**
- Action animation data that contains tracks for location, rotation, and scale; evaluated matrices, and/or marker names.  
