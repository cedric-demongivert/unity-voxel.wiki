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
Copy the file called "VoxelSaverEditor.cs" to asset file.

### How to use it
IN GAME MODE.
Right click on a VoxelMesh component's label to open up its context menu. Then select "Save VoxelMesh...".


***

## VOXEL LOADER
Load a binary file and creates a mesh.


### How to install
Copy the file called "VoxelLoader.cs" to asset file.

### How to use it
* Create an empty object.
* Add a "Mesh Filter" to the object.
* Add a "Mesh Renderer" to the object.
* In "Mesh Renderer"/Materials select the shader (StandardSpecular - Vertex color).
* Add the script "Map translator" to the object.
* Drag the "Mesh Filter" componant into the "Map translator" componant.
* On the "Map Translator" componant, right click and select "Load VoxelMesh". Then Select the binary file you want to load.


