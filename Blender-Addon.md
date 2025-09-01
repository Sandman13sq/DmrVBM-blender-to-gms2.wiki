## Organized by Collection
<img alt="wiki_collectionlinking" src="https://github.com/user-attachments/assets/266d2330-3209-4bb8-9fba-9be3094cfb62" />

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


## `CLL` Tab
<img width="379" height="251" alt="image" src="https://github.com/user-attachments/assets/a8d12615-d5a1-4d32-ad11-56d2866211a9" />

### Vertex Format
Each collection defines a format for the mesh content to export vertices with. All attributes can be set to export as bytes instead of floats format, where padding will be added to keep the format 4-byte aligned.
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

## Naming Hints

