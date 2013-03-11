The current version of ElVis is designed specifically for the pixel-exact visualization of high-order finite element meshes.  In an attempt to be as broadly applicable as possible, ElVis' core components make few assumptions about the form of the data to be visualized.  This approach is flexible, but introduces significant overhead for the user in terms of code that must be implemented.  In Version 2, we will refactor ElVis to provide more functionality at the expense of being slightly less broad.  

# Requirements 

## ElVis Input Module
Users wish to use ElVis as a high-order mesh-visualization and interaction system.  In this mode, ElVis will allow the user to interact with data inputs, but will not provide any field visualization capabilities.

  * Support OpenGL as the visualization system.  Cuda and OptiX will not be required.

## ElVis Visualization Module
This mode is similar to that which already exists---a cuda and OptiX interface for visualizing a model's fields on a desktop.

# Design 

