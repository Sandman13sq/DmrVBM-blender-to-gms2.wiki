# Organized by Collection
<img alt="image" src="https://github.com/user-attachments/assets/137df09d-e828-4f6c-a40a-7f2c850953f9" />


DmrVBM v1.5 uses a collection-based design, meaning models and model data is organized by collection.
- Collections can be marked for export. Marked collections will create a .vbm file when running the `Export Collection` operator.
- Export settings are stored per collection.
    - Exported format and actions use the settings of the actively exported collection (the one the operator is used on).
    - Since settings are stored per collection, they can be moved between blend files without losing information.
    - File name can be changed using the string field under the `CLL` tab. The collection name is the default if no name is provided.
- Collections can be linked as children to create variants.
    - Link collections in Blender by click-dragging a collection to another and holding the `Ctrl` key when releasing the mouse click.
    - The parent collections settings will be applied when creating the vbm file using content in the child collection.
    - To prevent the same collection being exported more than once in a pass, linked collections should NOT be marked for export.
- Elements with names starting with a non-alphanumeric character (`[0-9]` + `[A-Z]` + `[a-z]`) will be omitted from export.
    - This affects collections, objects, meshes, and modifiers.
    - `Armature` modifier is omitted when exporting with `BON` and/or `WEI` attributes.
    - Blender's outliner sorts based on character's ascii index: `.` > `[0-9]` > `A-Z` > `a-z` > `|` > `~` 

# `CLL` - Collection Tab
<img width="350" height="433" alt="image" src="https://github.com/user-attachments/assets/1dc7b998-3271-4b6b-b402-63742f1d7cc6" />

## Vertex Format
Each collection defines a format for the mesh content to export vertices with. All attributes can be set to export as bytes instead of floats , where padding will be added to keep the format 4-byte aligned.
Formats are defined through a list of pre-determined attributes in order:
- <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/8584d726-29b3-41f1-abbd-a353a97f5571" /> `POS` Position - 3D location of a vertex.
- <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/98149fd6-7b2c-4fda-a959-0abb0b4095e3" /> `NOR` Normal - Normal vector of a vertex. Points outward from surface. Used for lighting in shaders.
- `TAN` Tangent - Tangent vector, the "up" vector of the vertex based on its UV coordinate. Used for normal mapping in shaders.
- `BTN` Bitangent - Bitangent vector based on the vertex UV coordinate. Used for normal mapping, and can be calculated with `cross(normal, tangent)`.
- `COL` Color - Vertex color from given vertex color layer. Uses default value if the layer name is not found in object.
- `UVS` UV - Texture coordinate used in sampling pixels from a texture. Uses default value if layer with name is not found in object.
- `UV2` UV2 - Second texture coordinate.
- `BON` Bone - Bone index of vertex for vertex skinning. Used for skeletal animations.
- `WEI` Weight - Bone weight for vertex skinning. Used for skeletal animations.
- `GRO` Group - Vertex group value(s) of vertex. Uses default value if group with name is not found in object.

Game Maker's native format and default format for collections is: `POS3f COL4b UV2f`

# `OBJ` - Object Tab
<img width="353" height="526" alt="image" src="https://github.com/user-attachments/assets/1b1d7f80-8c87-416b-89eb-4e15f067eebc" />

## Mesh Scripts
Internal python scripts can be set to run per mesh when exporting. 
- `Pre Script` runs before applying modifiers. 
- `Post Script` runs after applying modifiers.
- Before running the script, the export object is selected alone and made the active object, accessed using `context.active_object`.

## Grouping and Naming
- `Use Material Names` appends the material name to the object when exporting.
- `Merge Meshes` joins meshes with names that match after truncating characters following and including "."
    - Ex: `"PoppieWear.top"` and `"PoppieWear.shorts"` will be merged into one object `"PoppieWear"`.

## List Buttons
- `Extended Info` - Displays extra info in item list.
- `Move Up / Move Down` - Moves object at index up or down in list. Only works if object is directly parented to the active collection.
- `Rename Objects` - Renames objects with the pattern `<collection_name>/<object_name>` while truncating characters past ".".
- `Clear Checksum` - Resets cache data from exports. Use if models are exporting without changes made in Blender.

## Active Object Settings
- Layer Mask - Used to group objects for access during runtime. 8 layers is shown by default, but more can be shown by changing the display count in the scene tab (Cog symbol.)
- Export Enabled - Object is included in export.
- Is Collision - Object will export as a Prism type instead of Mesh.

# `MTL` - Material Tab
<img width="456" height="347" alt="image" src="https://github.com/user-attachments/assets/b4f937f9-9c37-4bfa-ba84-83b534f136c5" />

## Material Operators
- `Fix Materials` - Aligns material node positions and resets Image node names to default ("Image Texture").
- `Texture Padding` - Pads edges of pixels in selected texture to fill in alpha gaps.

Visual of what Texture padding does:  
![wiki_padding](https://github.com/user-attachments/assets/1dcb572c-9fa8-4eeb-bcb2-0da0e49aa73e)


## Material Overrides
List to manage material overrides, where source materials on the left will be replaced with the override on the right on export.
- `Add / Remove` - Adds or removes override at current index.
- `Clear Checksum` - Resets cache for material images.

## Material Render Parameters
Each material has render parameters to change the draw state when rendering:
- Material Name - Name of material
- Shader Name - Name of shader to use when rendering with material. Uses shader set in scene tab by default.
- Texture - First texture to export with material.
    - Material also exports with texture node's interpolation and extrapolation settings.
- Transparency Flag - Uses gpu blending when rendering with material if active.

# `ANI` - Animation Tab


