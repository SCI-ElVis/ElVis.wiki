The current version of ElVis is designed specifically for the pixel-exact visualization of high-order finite element meshes.  In an attempt to be as broadly applicable as possible, ElVis' core components make few assumptions about the form of the data to be visualized.  This approach is flexible, but introduces significant overhead for the user in terms of code that must be implemented.  In Version 2, we will refactor ElVis to provide more functionality at the expense of being slightly less broad.  

The primary change in this feature is the separation of ElVis into two portions: the Pre-Process module, which handles visualization and interaction with a high-order mesh; and a Post-Process module, which handles visualization and interaction with a high-order mesh associated with one or more fields.  This is to accommodate users who wish to examine their meshes without the overhead of creating the Cuda and OptiX code ElVis currently requires.

## Requirement List
1. Separate the core into a pre-process and post-process module.  
  * This supports use case 1 by separating the mesh visualization from solution visualization

2. The post-process module must logically extend the pre-process module.
   * This supports use case 4 to allow the post-process module to perform all activities supported by the pre-process module.

3. The pre- and post-process module must support arbitrary viewports.
   * ElVis will expand into supporting both desktop and remote clients.  ElVis must be capable of sending a bitmap representation of the scene to support clients that don't have native OptiX, Cuda, or OpenGL support.

4. Both the pre-process and post-process core must have the ability to run in server mode, where they receive input commands, perform processing, then provide access to the results.
  * This supports use case 3, where the interaction with the model may not be occurring on the same machine doing the processing.

5.  The core is currently entirely separated from the data representation.  This, unfortunately, does require the plugin developer to implement a significant amount of code.  
  * The core will create a visualization-optimized, polynomial-based representation of both fields and geometry.  Natively support data representations involving hexahedra, prisms, tetrahedra, pyramids, quadrilaterals, and triangles.
  * For all element types, curved faces and edges will also be supported.  
  * A separate model-conversion utility will allow users to convert models from their native format to ElVis' internal format.
  * ElVis will natively support all pre-processing operations involving straight-sided, straight-edged elements.
  * This requirement addresses the needs of Use Case 5. 