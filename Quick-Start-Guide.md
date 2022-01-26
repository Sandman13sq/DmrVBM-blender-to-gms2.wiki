# Quick Start Guide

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
	
	vertex_position_3d(vb_tri, -1, 0, 0); // First Vertex
	vertex_color(vb_tri, c_red, 1);
	vertex_texcoord(vb_tri, 0, 0);
	
	vertex_position_3d(vb_tri, 1, 0, 0); // Second Vertex
	vertex_color(vb_tri, c_green, 1);
	vertex_texcoord(vb_tri, 0, 0);
	
	vertex_position_3d(vb_tri, 0, 2, 0); // Third Vertex
	vertex_color(vb_tri, c_blue, 1);
	vertex_texcoord(vb_tri, 0, 0);
	
	vertex_end(vb_tri); // Tell GMS that the vertex buffer is finished

- When the format is no longer needed call `vertex_format_delete(<format>)` to free it from memory.



