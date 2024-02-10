# Repeat Exports

![Repeat Exports](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/wiki/wiki_repeatexport.png)

When exporting outside of queues, calculated data can be set to save within the object to reduce time when re-exporting. This is useful for cutting down time when making small changes to objects. This behavior can be set to on and off, and cleared with provided buttons.

## Recent Exports
- `VB` and `VBM` buttons opens a dialog to export the selected objects as a .vb or .vbm file respectively.
- Following rows shows stored exports for the active object, active armature, and active collection.
	- After exporting, the button will change to the path of the recent export.
	- Click the ★ star icon to one-click export without the dialog window.
- Caching and writing recent exports can be toggled on and off, and cleared with the `X` button.
	- Enabling caching saves exported mesh data for the given format in the object.
	- Enabling recent saves export dialog parameters in the object.
- `Data Files Path` sets the starting path to prepend to exports.
	- Queue paths that make use of this field will show "<DATA_PATH>" in the path string.