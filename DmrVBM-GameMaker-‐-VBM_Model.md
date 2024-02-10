# VBM_Model

Contains array of VBM_Mesh, VBM_Animations, and bone data. Created and returned when using `OpenVBM()`.  
VBM_Mesh contains dynamic data, and must be freed when not in use via VBM_Model.Clear() or `VBMFree(model)`.

Example of VBM_Model function calls (See [Quick Start Guide](https://github.com/Sandman13sq/DmrVBM-blender-to-gms2/wiki/quick-start-guide) for detailed process):
```
// Create Event
model = OpenVBM("treat.vbm");
animator = model.CreateAnimator();
texturesprite = sprite_add("treat_texture.png", 1, false, false, 0, 0);
texture = sprite_get_texture(texturesprite, 0);

// Draw Event
model.Submit(pr_trianglelist, texture);

// Clean Event
VBMFree(model);
sprite_delete(texturesprite);
```

## VBM_Model

Methods listed with a trailing `&` can be chained (the method returns `self`)  
Ex: 
```
treat.Open("model.vbm").Freeze();
```

---
### Data

**Open(`path`, `flags`)**
>Reads vbm file at `path` with given `flags`.  
>Flags are constants starting with header `VBM_IMPORTFLAG_...`  
>- `VBM_IMPORTFLAG_FREEZE` - Freezes all loaded mesh buffers.
>- `VBM_IMPORTFLAG_MERGE` - Merges added buffers into one mesh.

**Duplicate()**
>Returns a deep copy of the model struct.

**Clear()**
>Removes all dynamic data from model including vertex buffers, vertex formats, structs, etc.  
>This function is called before removing struct from memory when calling [VBM_Free()]()

**ClearMeshes()**
>Removes all mesh data from model.

**ClearBones()**
>Removes all bone data from model and resets related arrays.

**ClearAnimations()**
>Removes all animation data from model.

---
### Meshes

**Freeze()** &
>Freezes all vertex buffers for all meshes in model.

**Submit(`primitive_type`, `texture`)** &
>Submits all mesh vertex buffers with given `primitive_type` and `texture`.  
>Meshes with `visible` set to false will be skipped.

**SubmitIndex(`index`, `primitive_type`, `texture`)** &
>Submits mesh at `index` using given `primitive_type` and `texture`.  

**SubmitName(`meshname`, `primitive_type`, `texture`)** &
>Submits meshes matching `name` using given `primitive_type` and `texture`.  

**VisibleSet(`visible`)** &
>Sets visible state to `visible` for all meshes.

**VisibleSetIndex(`meshindex`, `visible`)** &
>Sets visible state of mesh at `meshindex` to `visible`.

**VisibleSetName(`meshname`, `visible`)** &
>Sets visible state of meshes matching `meshname` to `visible`.

**VisibleToggleIndex(`meshindex`)** &
>Toggles visible state of mesh at `meshindex`.

**VisibleToggleName(`meshname`, `prioritize_visible`=false)** &
>Toggles visible state of meshes matching `meshname`.  
>If `prioritize_visible` is true, non-visible meshes will be set to on first, then off.  
>If `prioritize_visible` is false, visible meshes will be set to off first, then on.  

---
### Animations

**BakeAnimations()** &
>Bakes all model animations to intermediate poses using the model's bone name order.

**CreateAnimator(`num_layers`=1)**
>Creates, stores, and returns new VBM_Animator initialized with `num_layers` layers fitted for model.  
>Animations stored in model are automatically added to animator.

---
### Accessors

**MeshCount()**
>Returns number of meshes in model.

**MeshNames()**  
>Returns array of mesh names stored in model.

**MeshGet(`_meshindex`)**  
>Returns mesh at index `_meshindex`.  

**MeshFind(`_meshname`)**
>Returns first mesh found with name `_meshname`.  

**BoneCount()**
>Returns number of bones in model.

**BoneNames()**
>Returns array of bone names stored in model.

**BoneGet(`_boneindex`)**
>Returns bone at index `_boneindex`.

**BoneFind(`_bonename`)**
>Returns first bone found with name `_bonename`.

**BoneParentIndices()**
>Returns array of parent indices per bone index.

**BoneLocalIndices()**
>Returns array of local-space matrices (parent -> bone) per bone index.

**BoneInverseIndices()**
>Returns array of inverse armature-space matrices per bone index.

**Animations()**
>Returns array of animations in model.

**AnimationNames()**
>Returns array of animation names in model.

**AnimationCount()**
>Returns count of animations stored in model.

**AnimationGet(`_animationindex`)**
>Returns animation at index `_animationindex`.

**AnimationFind(`_animationname`)**
>Returns first animation found with name `_animationname`.


