<a name="title"> On this page, I'm going to explain how the editor works and some basic concepts. </a>

## Contents
* [¿What is a graph-based system?](#system)
* [Interface](#interface)
* [Graph canvas controls](#gc_controls)
* [Camera controls](#c_controls)
* [Nodes](#nodes)
    * [Interface](#n_interface)
    * [Node panel](#n_panel)
    * [How to connect nodes](#nodes_connect)
* [Your first emitter](#f_graph)
* [Loading, saving and exporting](#take_away)

<br/>

## <a name="system">¿What is a graph-based system?</a>

In a graph-based system, all the logic of the application works around a graph. Who is composed of a set of nodes, 
a node is a piece of code that receives some kind of input and generates an output.

![Node representation](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/node_diagram.png)  
_Diagram of how a node works._

<br/>

## <a name="interface">Interface</a>

The interface is divided into three principal parts:  

<img src="https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/editor_interface.png" alt="Dixie Interface" width="950"/>  

_Dixie interface._  

1. Navigation bar: positioned on the top of the interface, here you can find the buttons for load and save the work, for play, reset and stop the particle simulation and the display of the demos and help.
2. Graph canvas: positioned on the left side of the interface, you can use it to add, delete, and edit the graph's nodes.
3. WebGL canvas: positioned on the right side of the interface, this canvas allows you to see in real-time the particle changes and you can find the buttons for editing the background and the visibility and colour of the grid and the particle line projection.

<br/>

## <a name="gc_controls">Graph canvas controls</a>

You can move around the canvas doing a left-click and dragging, for zoom in and zoom out you can use the mouse wheel and you can add, delete and edit the graph's nodes you have the following options.

To add a node you can:
* Do a right-click on the canvas and then left-click on add node. 
   
![Add by right-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/rc_add_node.png)  
_Adding a node by right-clicking._

* Do a double left-click and use the search bar to find the node. 
   
![Add by double-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/dlc_add_node.png)  
_Adding a node by double left-clicking._

To delete a node you can:
* Do a right-click on the node and then left-click on remove.    

![Delete by right-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/delete_node.png)  
_Deleting a node by right-clicking._

* Do a double left-click on the node, this will displace an information window and then do a left-click on delete.    

![Delete by double-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/delete_node_panel.png)  
_Deleting a node using the information window._

To edit a node you can:
* Do a right-click on the node and then left-click on properties.
    
![Edit by right-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/edit_node_prop.png)  
_Editing a node by right-clicking._

* Do a double left-click on the node, this will displace an information window, this window contains all the properties of the node. 
   
![Edit by double-click](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/edit_node_panel.png)  
_Editing a node using the information window._

<br/>

## <a name="c_controls">Camera controls</a>

In order to apply displacements of the camera you can use the following keys of the keyboard:
* <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> &rarr; To move the camera around.
* <kbd>Q</kbd>, <kbd>E</kbd> &rarr; To move up and down the camera.
* The mouse wheel to zoom in and zoom out.
* Left, right or middle-click and drag to rotate the camera.

<br/>

## <a name="nodes">Nodes</a>

### <a name="n_interface">Nodes interface</a>

![Node Interface](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/node_interface.png)  
_Node interface._

The nodes interface is divided into four parts:
1. Title &rarr; Positioned on the top of the interface you can find the title of the node.
2. Inputs &rarr; Positioned on the left of the interface you can find all the inputs of the node.
3. Outputs &rarr; Positioned on the right of the interface you can find all the outputs of the node.
4. Widgets &rarr; Positioned on the bottom of the interface you can find the widgets of the node.

### <a name="n_panel">Node panel</a>

The following panel is displayed when you do a double left-click on a node:

<img src="https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/node_panel.png" alt="Node panel" height="500"></img>  
_Node panel._

The nodes panel interface is divided into five parts:
1. Title &rarr; Position on the top of the panel, you can find the title of the node.
2. Close button &rarr; A button to close the panel, you can close it by pressing <kbd>Esc</kbd>.
3. Description &rarr; A brief description of what the node does.
4. Properties &rarr; A list of the node's properties, you can display the description by hovering a property.
5. Delete button &rarr; This button deletes the node.

### <a name="nodes_connect">How to connect nodes</a>

![Connecting nodes](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/gif/connectNodes.gif)  
_A showcase of how to connect nodes._

For connecting the nodes all you have to do is drag one of the outputs to a valid input, the possibilities will be highlighted.

<br/>

## <a name="f_graph">Your first graph</a>

![Creating your first graph](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/gif/GifGraph.gif)  
_A showcase of how to create your first graph._

To make a particle system, the first node that you have to add is an emitter node, then connect this node into a init node if you want that the particles have custom properties then you have to add a particle data node and connect it to the init node.

<br/>

## <a name="take_away">Loading, saving and exporting</a>

To load a work first to all, you have to save it. When you click the export button two options are displayed: 
 
![Export options](https://github.com/Pagunasa/tfg-gmj/blob/master/wiki_media/The%20editor/images/export_options.png)  
_Export options._  

* Save to DX file  &rarr; will save the graph for use later in the editor.
* Export for external usage &rarr; will download the textures, meshes, and will generate two files one for the and the other for the editor.

To load a graph, you have to click on the load button and search the DX file.