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

