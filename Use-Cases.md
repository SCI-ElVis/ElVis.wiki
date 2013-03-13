On this page, we give details about the use cases that will be supported by ElVis 2.0.

## Pre-Processing Use Cases
### Use Case 1: Mesh Visualization
A user wishes to view the structure of their high-order mesh in ElVis.  This includes
 * 2D and 3D elements.
 * 3D elements with curved faces and edges.
 * 2D elements on a plane with or without curved edges.
 * Arbitrary 2D elements in 3D space.
 * Visualization of wireframe or solid elements.
 * User interaction to select elements or groups of elements for visualization.
 * OpenGL support

The user will often wish to view the mesh before generating solutions.

### Use Case 2: Curved element visualization
The user wishes to visualize the curved faces and edges of the high-order elements (to, for example, determine if an element is invalid and self-intersects).

1. User selects the face to visualize.
2. ElVis displays the face as a triangular mesh, using a default level of refinement.
3. User increases or decreases the refinement level to achieve the desired level of accuracy and performance.

### Use Case 3: Thin-Client Interaction
A user wishes to view the structure of the high-order mesh in ElVis, but the hardware is not capable of loading the data, or the user wishes to view data hosted on a remote server.  In this mode, visualization commands are sent over a network connection from ElVis to a thin-client that is capable of rendering those commands.

  * A browser-based approach allows the user to easily connect to a running ElVis process.
  * The user may have limited bandwidth available.

_Is there a need to support tablets and smart phones?  Do they have OpenGL capability?  Does a WebGL interface easily extend to these platforms?_

## Post-Processing Use Cases
Users desire all functionality present in ElVis 1.0 in terms of post-processing functionality.

### Use Case 4: Mesh visualization in Post-Process
A user wishes to perform mesh visualization on a simulation which consists of a mesh and a field, and is therefore running in the post-process module.  The post-process module contains all of the functionality of the pre-process module, and therefore provides the same interface to the user for mesh visualization.

## Plugin Use Cases

### Use Case 5: Plugin Development 

A user wants to visualize his mesh in a currently unsupported simulation environment.  A plugin allows this, but the user does not have much programming experience, and will move to a different visualization system if plugin development is too difficult.