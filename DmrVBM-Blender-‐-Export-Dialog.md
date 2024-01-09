# Export Dialog

![Export Dialog](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/wiki_dialog.png)

The contents of the model file can be set in the file export dialog. There are options for which objects to export, how to process meshes, skeleton, and action data; as well as a preview of what the exported file will contain. After desired options are set, click `Export VBM` to export the file.

## Export Settings
- Queues can be written to from the dialog:
	- Select a predefined queue or type in a new queue name.
	- Click the Pencil icon to save the queue to the scene.
- The type of file to export can be changed by selecting `Vertex Buffer` or `VBM File`.
	- At the moment, the file extension does not update in the dialog when this is changed. The extension will be corrected on export.
- The contents of the file can be enabled in the VBM row if the file type is set to VBM. VB files includes only meshes.
	- `Meshes` writes mesh objects and objects that can be converted to mesh in file.
	- `Skeleton` writes armature bone data to the file. An armature object must be selected or the parent of one of the mesh objects.
	- `Animations` writes action data to the file. This includes bone transforms as well as property curves.
- `Compression` sets the zlib compression level of the resulting file.
	- 0 = No compression, 1 = Low compression, 9 = Max compression, -1 = Default compression (currently 5).
- `Copy Textures` writes images found in mesh materials and writes them to the file location of the exported model.


