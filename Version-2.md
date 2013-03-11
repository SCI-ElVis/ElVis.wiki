The current version of ElVis is designed specifically for the pixel-exact visualization of high-order finite element meshes.  In an attempt to be as broadly applicable as possible, ElVis' core components make few assumptions about the form of the data to be visualized.  This approach is flexible, but introduces significant overhead for the user in terms of code that must be implemented.  In Version 2, we will refactor ElVis to provide more functionality at the expense of being slightly less broad.  

## Requirements 

### ElVis Input Module
Users wish to use ElVis as a high-order mesh-visualization and interaction system.  In this mode, ElVis will allow the user to interact with data inputs, but will not provide any field visualization capabilities.

  * Support OpenGL as the visualization system.  Cuda and OptiX will not be required.

### ElVis Visualization Module
This mode is similar to that which already exists---a cuda and OptiX interface for visualizing a model's fields on a desktop.

## Design 
In this section, the term pre-process involves working with the model's mesh without considering the field, and post-process is working with the mesh and field.

### Project Restructuring
Divide the ElVis core into two components, the pre-process core and the post-process core.  
  * Pre-Process Core
    * The pre-process core is capable of viewing meshes and exposing user-interaction to the mesh.  
  * Post-Process Core.  This core contains all functionality of the pre-process core, with the following additions:
    * Ability to load a field for the mesh.
    * Ability to visualize the field using Cuda/OptiX/OpenGL.

The post-process core extends the pre-process core.  Therefore, the post-process core can be used anywhere a pre-process core can be used.

All plugins will be required to support the same structure.  User who only wish to use the pre-processing capabilities will need to write a pre-process plugin.  Users wishing to use a post-process plugin will need to write a post-process plugin that includes all pre-process functionality.

### Pre-Process Core
Several options here
 * Use Nektar++ SpatialDomains as the model representation.  User models will first be converted to Nektar++ format in a separate step.
    * Pros - less work reinventing the wheel.
    * Cons - Users will have to convert any time they make a change to the model, and we wont' be able to provide the inverse.

 * Create our own class hierarchy for elements.  Customization is through inheritance.


