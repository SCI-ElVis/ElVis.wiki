On this page, we give details about the use cases that will be supported by ElVis 2.0.

## Pre-Processing Support
### Mesh Visualization
A user wishes to view the structure of their high-order mesh in ElVis.  This includes
 * 2D and 3D elements.
 * 3D elements with curved faces and edges.
 * 2D elements on a plane with or without curved edges.
 * Arbitrary 2D elements in 3D space.
 * Visualization of wireframe or solid elements.
 * User interaction to select elements or groups of elements for visualization.
 * OpenGL support

The user will often wish to view the mesh before generating solutions.

### Thin-Client Interaction
A user wishes to view the structure of the high-order mesh in ElVis, but the hardware is not capable of loading the data, or the user wishes to view data hosted on a remote server.  In this mode, visualization commands are sent over a network connection from ElVis to a thin-client that is capable of rendering those commands.

  * A browser-based approach allows the user to easily connect to a running ElVis process.
  * The user may have limited bandwidth available.