DmrVBM v1.5 uses a collection-based design, meaning models and model data is organized by collection.
- Collections can be marked for export. Marked collections will create a .vbm file when running the `Export Collection` operator.
- Export settings are stored per collection.
    - Exported format and actions use the settings of the actively exported collection (the one the operator is used on).
    - Since settings are stored per collection, they can be moved between blend files without losing information.
- Collections can be linked as children to create variants.
    - Link collections in Blender by click-dragging a collection to another and holding the `Ctrl` key when releasing the mouse click.
    - The parent collections settings will be applied when creating the vbm file using content in the child collection.
    - To prevent the same collection being exported more than once in a pass, linked collections should NOT be marked for export.

<img width="1788" height="300" alt="wiki_collectionlinking" src="https://github.com/user-attachments/assets/266d2330-3209-4bb8-9fba-9be3094cfb62" />
