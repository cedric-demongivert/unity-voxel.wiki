# Mesh Saver 

<https://github.com/pharan/Unity-MeshSaver>

## How to Install
Just copy the folder called MeshSaver into your project's Assets folder, or drag it into Unity's project panel.

## How to Use
Right click on a MeshFilter component's label or click on its gear icon to open up its context menu. Then select either "Save Mesh..." or "Save Mesh As New Instance...". Note that "Save Mesh..." will not work if the mesh comes from an imported 3D asset/prefab.


## How to Load a saved Mesh
* Create an empty Object
* Add a "Mesh Filter"
* In Unity explorer, look for your Saved Mesh and drag it to into the Mesh input of your Mesh Filter.
* Add a "Mesh Renderer"
* In MeshRender/Materials select the shader (StandardSpecular - Vertex color)
