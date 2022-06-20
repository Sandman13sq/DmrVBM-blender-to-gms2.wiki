# Installation
- Go to `Edit` > `Preferences` > `Add-ons`.
- Click on `Install` on the top right.
- Navigate to the `DmrVBM` folder.
- Click on `DmrBlender_VBM.zip` and click `Install Add-on`.
- Find the imported addon and enable it by clicking its checkbox.  
        - Type "dmr" in the search box if you don't see it.  
        - Make sure the `Community` box is highlighted on the top.  
- Click the settings box on the bottom-left and click "Save Preferences" to keep the addon after closing Blender.
- Close the Preferences Window.
- The export panel can be found in `Properties` > `Scene Properties`.  
- Should be in the bottom area on the right of the screen. If not, the Editor Type can be set to Properties with the top left button of any area.
    - Shift + F7 also works.    

![Export Panel](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/tutorial2-vbmpanel.png)

---

# Vertex Buffer Export Dialog
When ready to export a vertex buffer, click on `Export VB` or `Export VBM`. You will be presented with this dialog:  

![Export Panel](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/vbm-vbdialog0.png)

Adjust the fields on the right side of the dialog to customize file export:
### Simple Options
- **Collection** - Group of objects to export. This can be the currently selected objects, a collection in the current scene, or an export list.
- **Batching** - Allows multiple file exports in one call. Can export by object name, mesh name, or by material.
    - When doing batch export, filenames are a joined string based on batch type: "<filename><object/materialname>.vb(m)"
- **Grouping** (VBM Only) - Join exported vertex buffer data by object or material.
- **Delimiter** - Character that marks the end of a group or batched name. Data is joined by the final name.
    - For example, say the delimiter is set to a single hyphen '-'. If batching or grouping by material and two separate materials have names like "body-leg" and "body-arm", the final name for the vb data will be "body" for both, meaning their data will join together before exporting.
- **Export Armature** (VBM Only) - Write armature data to VBM file. If off, bone count will be 0.
- **Apply Armature** - Allows the `Armature` modifier to be applied when preparing vb data. 
    - Usually leave on for static exports, off for rigged exports (Using Bone Indices + Weights).
- **Deform Only** - Only export bones with the `Deform` box checked.

### Vertex Attributes


### More Options

# Action Export Dialog


# Export Lists