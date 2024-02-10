# Dissolve Tree

![Dissolve Tree](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/blob/main/images/wiki/wiki_dissolvetree.png)

Exported bones can be dissolved during export - meaning weights for that bone are transferred to the first non-dissolved recursive parent bone, and the dissolved bone is omitted from the exported skeleton.

Dissolve tree is stored per object, NOT per armature.

## Dissolve Tree
- `Build Dissolve Tree` populates the tree with deform bones. 
	- Rebuilding the tree keeps the dissolve state of previous bones.
- The `X` button clears the dissolve tree.
- `Enabled` toggles the use of the tree in exports.