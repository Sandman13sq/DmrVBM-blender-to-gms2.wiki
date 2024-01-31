# Export Dialog

![Export Dialog](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/wiki/wiki_dialog.png)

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
- `Collection` considers all objects in the given collection for checkout.
- `Armature` considers armature object and all child objects of armature for checkout.
	- If `Collection` is not set, `Armature` is used. If `Armature` is not set, all scene objects are used.
- `Batching` sets the method to split files. Use to export multiple files in one export call.
	- `No Batching` exports single file.
	- `By Object Name` exports multiple files to "<filename><object_name>.vbm" by object.
	- `By Mesh Name` exports multiple files to "<filename><mesh_name>.vbm" by mesh.
	- `By Parent Armature` exports multiple files to "<filename><armature_name>.vbm" by armature.
- `Grouping` sets the method to group meshes in VBM file.
	- `By Object` exports meshes by object, the same order they appear in Blender's outliner.
	- `By Frame` evaluates and exports meshes per frame using the scene's frame range. This can be used as an alternative to exporting animations, instead of using actions.
- `Pose` sets the action to use for objects' parent armature when exporting. This is ignored if a bone-related attribute is used in vertex format.

## Vertex Buffer Options
- Set the format to use for meshes on export.
- `Pre Script` sets a script to run when processing each mesh **before** modifiers are applied.
- `Post Script` sets a script to run when processing each mesh **after** modifiers are applied.
- `Flip UVs` inverts the Y-coordinate of uvs for export. (uv.y = 1-uv.y for each uv)
- `Fast VB Building` uses the depsgraph evaluated mesh for export instead of applying modifiers
	- The depsgraph mesh is the same as what appears in the 3D view. Visible modifiers will be used.
- `Use Cache` tests each mesh against the stored cache for changes, and skips calculation if data has not changed.
	- Disabling this re-calculates mesh data every export.
- `Alphanumeric Modifiers` applies modifiers if their name starts with a letter or number.
	- Ex: `"Solidify"` will be applied, `!Solidify` will be skipped.

## Skeleton Options
- `Deform Only` includes only bones with the `use_deform` flag set.
	- This includes support for complex rigs made with the Rigify addon.
- `Add Zero Bone` inserts a bone in the zero position before the armature bones.

## Checkout Options
- Delimiter options trims exported data names.
	- Name up to and including the first field is removed, and starting from the second field to the end is removed.
	- Ex: If first field is "-" and second is ".", then "treat-wear.top" converts to "wear"
	- Meshes with the same name are merged in export,
	- If fields are empty, no name trimming is performed.
- `Visible Only` only includes objects that are actively visible in export.
- `Selected Only` only includes objects that are currently selected in export.
- `Alphanumeric Only` only includes objects with names starting with a letter or number in export.
- Following the checkout options is a review of files to be exported.
