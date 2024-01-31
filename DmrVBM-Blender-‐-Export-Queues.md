# Export Queues

![Export Queues Panel](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/wiki/wiki_exportqueues.png)

This panel is used to design exports to execute ahead of time, so that files can be updated with one click. The queue field on the export dialog is used to update queue parameters. 

An example of use would be creating a queue group for common characters, one for each character's rig, another group for enemies, and another for a collection that uses common shapes.

## Top Bar
The top bar contains view options and buttons to organize.
- `Show Paths` reveals filepaths below each queue entry.
- `Group Indices` swaps group colors for group numbers.
- `Relative Paths` and `Absolute Paths` sets all queue paths to relative (to Blender file) and absolute respectively.
- The `★ Export Queues` button executes all enabled export queues.
	- The buttons to the right executes all enabled queues for the button's group.
- The `Select/Deselect` button toggles the enabled state of all queues.
	- The buttons to the right toggles the enabled state for the button's group.

## Queue List
List of queues defined for the current scene.
- The enabled checkbox allows the queue to be executed via the Top Bar buttons.
- The field with the pose icon sets the armature to use in export. This includes the armature's children as well.
- The field with the box icon sets the collection to use in export. This includes all of the collection's children objects.
- Window icon opens the [Export Dialog](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/wiki/DmrVBM-Blender-%E2%80%90-Export-Dialog) with the parameters from the queue applied.
- The ★ star icon executes the queue with its parameters.

## Active Queue
Parameters for exporting queues.
- Set the queue's group with the color icons to the right.
- The filepath string is visible at the bottom of this section.
