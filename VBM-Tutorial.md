# VBM Guide

This guide shows how to use create vertex buffers in GMS2, load vertex buffers using DmrVBM, and load VBM data using DmrVBM.  
This guide will not cover everything there is about 3D modeling or development. It is designed to show you around the DmrVBM library.  
References I have found useful will be listed at the end of this guide.

# Vertex Buffers (Tutorial 1)
Vertex buffers hold information for drawing vertices in the GPU. Data for each vertex is stored contiguously in the buffer, meaning once data for one vertex ends, the next starts right after.  
In GMS2, vertex buffers require a **vertex format** that defines attributes for each vertex. Most vertex attributes are stored as 32-bit floating point values. GMS2's default attributes are position (3 floats), color (4 bytes converted to floats), and texture coordinates (2 floats).  
  
The following code defines a vertex format for the default GMS shader:  

	vertex_format_begin();	// Tell GMS that we're defining a format  
	vertex_format_add_position_3d();	// Vertex Position  
	vertex_format_add_color();		// Vertex Color + Alpha  
	vertex_format_add_texcoord();		// Vertex Texture Coordinate/UV  
	vbf_simple = vertex_format_end();	// Tell GMS we're done defining the format. Store format in variable

The following code defines a vertex buffer using the above format:

	vb_tri = vertex_create_buffer();
	vertex_begin(vb_tri, vbf_simple); // Tell GMS to prepare for writing

	vertex_position_3d(vb_tri, 100, 200, 0); // First Vertex
	vertex_color(vb_tri, c_red, 1);
	vertex_texcoord(vb_tri, 0, 0);

	vertex_position_3d(vb_tri, 300, 200, 0); // Second Vertex
	vertex_color(vb_tri, c_green, 1);
	vertex_texcoord(vb_tri, 0, 0);

	vertex_position_3d(vb_tri, 200, 100, 0); // Third Vertex
	vertex_color(vb_tri, c_blue, 1);
	vertex_texcoord(vb_tri, 0, 0);

	vertex_end(vb_tri); // Tell GMS that the vertex buffer is finished

To draw our vertex buffer, `vertex_submit()` is used to send the buffer to the GPU and render to the screen:

	vertex_submit(vb_tri, pr_trianglelist, -1);	// Send VB to GPU to render

A triangle should render to the screen with red on the bottom-left, green on the bottom-right, and blue on the top.  
![Image of triangle](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/tutorial1-triangle.png)

When we are finished using our buffer and format, we call `vertex_delete_buffer()` and `vertex_format_delete()` respectively:

	vertex_delete_buffer(vb_tri);
	vertex_format_delete(vbf_simple);

# Loading an Exported Vertex Buffer from Blender (Tutorial 2)
Of course it's very tedious to write out vertex buffers by hand, so we'll use Blender to do the hard work for us.  

Open Blender and install the DmrVBM Blender addon:
- Go to Edit > Preferences > Add-ons.
- Click on "Install" on the top right.
- Navigate to the DmrVBM folder.
- Click on DmrBlender_VBM.zip and click "Install Add-on".
- Find the imported addon and enable it by clicking its checkbox.
 - Type "dmr" in the search box if you don't see it.
 - Make sure the "Community" box is highlighted on the top.
- Click the settings box on the bottom-left and click
  "Save Preferences" to keep the addon after closing Blender.
- Close the Preferences Window.

The export panel should now appear in Properties > Scene Properties  
![Scene Properties Panel](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/tutorial2-vbmpanel.png)

Since we exported from Blender we need to load the `.vb` file into GMS. Here is our first call from DmrVBM:

    vb_axis = OpenVertexBuffer("axis.vb", vbf_simple); // Load "axis.vb" from file

This returns a vertex buffer from a file, checking if the file is compressed or not first. 

