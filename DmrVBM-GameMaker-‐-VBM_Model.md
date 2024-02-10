# VBM_Model


## VBM_Model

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
---
### 

