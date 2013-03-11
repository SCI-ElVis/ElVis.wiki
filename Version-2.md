The current version of ElVis is designed specifically for the pixel-exact visualization of high-order finite element meshes.  In an attempt to be as broadly applicable as possible, ElVis' core components make few assumptions about the form of the data to be visualized.  This approach is flexible, but introduces significant overhead for the user in terms of code that must be implemented.  In Version 2, we will refactor ElVis to provide more functionality at the expense of being slightly less broad.  

## Requirements 
The primary change in this feature is the separation of ElVis into two portions: the Pre-Process module, which handles visualization and interaction with a high-order mesh; and a Post-Process module, which handles visualization and interaction with a high-order mesh associated with one or more fields.  This is to accommodate users who wish to examine their meshes without the overhead of creating the cudas and OptiX code ElVis currently requires. 

### Pre-Process Module
The primary functionality of the pre-process module is the visualization of and interaction with a high-order finite element mesh.  Supported meshes must have the following characteristics:
  * Consist only of the following element types:
    * 3D: Hexahedron, tetrahedron, prism, square-based pyramid, where faces and edges can be curved.
    * 2D: Quadrilateral and triangle, where edges or the entire element can be curved.
  * Do not need to be conforming.
  * Must support the following queries:
    * Point in element - is a given point inside a given element.
    * Neighboring element.  For conforming meshes, which two elements is a given face adjacent to.  For non-conforming meshes, which elements is a given face adjacent to.
    * List of vertices associated with the element
    * A functional representation of a face to allow ElVis to tesselate it.

The Pre-Process module will consist of a core library, which contains all of the data associated with a model, and one or more visualization modules.  All visualization modules will use OpenGL as their base visualization system.  The specific OpenGL implementation used is not defined.


### Post-Process Module
The primary purpose of the post-process module is to visualize meshes and fields.
The post-process module exists in a library separate from the Pre-Process module.  This allows for users who only with the pre-process module to compile ElVis without the external requirements of the post-process module.  The post-process module logically extends the pre-process module and will contain all of the functionality present in the pre-process module.

The post-process module is similar in many ways to the existing ElVis functionality, which consists a cuda and OptiX interface for visualizing a model's fields on a desktop.  The primary difference will be in the way that the model is represented.  The goal of this module will be to reduce the programming burden on the extension developer by moving as much logic as possible to ElVis.  

The post-process module will
  * Define a common GPU structure for meshes that will allow the entire mesh to be stored and manipulated using only the API calls from the pre-process module.
     * One exception - curved faces will require custom plugin support, as curved faces can be represented with different basis functions.  
  * Provide OpenGL/OptiX interoperability.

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

## Pre-Process Core
Several options here
 * Use Nektar++ SpatialDomains as the model representation.  User models will first be converted to Nektar++ format in a separate step.
    * Pros - less work reinventing the wheel.
    * Cons - Users will have to convert any time they make a change to the model, and we wont' be able to provide the inverse.

 * Create our own class hierarchy for elements.  Customization is through inheritance.

The core will provide the following interface for visualization tools
 * Queries on the model (number of elements, number of elements of each type).

### Class Hierarchy
**Mesh** A representation of a mesh.

## Post-Process Core

### Class Hierarchy
**Field**