# Mesh Saver 

## BY PHARAN
<https://github.com/pharan/Unity-MeshSaver>

Thanks to this we can save a mesh in asset format and reload it.
We loose the voxel idea.



###  How to Install
Just copy the folder called MeshSaver into your project's Assets folder, or drag it into Unity's project panel.

### How to Use
Right click on a MeshFilter component's label or click on its gear icon to open up its context menu. Then select either "Save Mesh..." or "Save Mesh As New Instance...". Note that "Save Mesh..." will not work if the mesh comes from an imported 3D asset/prefab.


### How to Load a saved Mesh
* Create an empty Object
* Add a "Mesh Filter"
* In Unity explorer, look for your Saved Mesh and drag it into the Mesh input of your Mesh Filter.
* Add a "Mesh Renderer"
* In MeshRender/Materials select the shader (StandardSpecular - Vertex color)



***


## VOXEL SAVER
Save the structure of a VoxelMesh into a binary file.
No optimisation.


### How to install
Copy the file called "VoxelEditor.cs" to asset file.

### How to use it
Right click on a VoxelMesh component's label to open up its context menu. Then select "Save VoxelMesh..."

### How to load a vxl file
WIP
