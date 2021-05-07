<a name="title">The official support for Three.js allows a cleanly and easy way to import your particles.</a>

## Contents
* [Instalation](#instalation)
* [Implementation](#implementation)
* [Important functions](#imp_func)
    * [move](#move)
    * [resetMove](#reset_move)
    * [rotateX](#rotate_x)
    * [rotateY](#rotate_y)
    * [rotateZ](#rotate_z)
    * [scaleXYZ](#scale)
    * [resetTransforms](#reset_transforms)

<br/>

## <a name="instalation">Instalation</a>
You have to add to your three.js environment two files dixieAPI.js and threeDixie.js, you can find dixieApi.js [here](https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/dixieApi.js) and threeDixie.js [here](https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/ThreeDixie.js).

In order to work properly threeDixie imports OBJLoader, an external module for load obj. To include it properly, you must use the following structure:

```javascript
//First load the API
<script type="text/javascript" src="https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/dixieApi.js"></script>;

//Then your main
<script type="module">
	import "your_main.js"
</script>;
```

And inside your main use the import clause: 

```javascript
//Importing three.js
import * as THREE from 'https://threejs.org/build/three.module.js';
//importing threeDixie
import { ThreeDixie } from "https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/ThreeDixie.js"
```

<br/>

## <a name="implementation">Implementation</a>
The implementation is very straightforward. With only four lines you'll be able to start rendering your particles.

Inside your init function you have to create a ThreeDixie object, pass the scene and then use this object to load the graph:

```javascript
let threeDixie = new ThreeDixie( scene );
threeDixie.load( graph_url, graph_directory, graph_name, position );
```

The threeDixie load function has the following inputs:
* graph_url &rarr; Where the JSON file is saved.
* graph_directory &rarr; Where is the main folder where the mesh and atlas folder is saved.
* graph_name &rarr; With which name you want to save the graph, if empty a default name will be set.
* position &rarr; In which position you want to set the graph, if empty will be the one defined in the editor.

It's important to disable the three.js option that automatically sorts the objects, so when you create your renderer you must do this:

```javascript
renderer.sortObjects = false;
```

And the last line you have to write is inside the renderer animation:

```javascript
threeDixie.update( dt, camera );
```
Where his inputs are:
* dt &rarr; The time passed, in ms, until the last frame.
* camera &rarr; The camera that you're using.

If you don't know how to compute the dt, I recommend you to use THREE.Clock(). In your init you create it:

```javascript
//Initialize and start the clock
clock = new THREE.Clock();
clock.start();
```

And inside animation, when the update function is called you can directly put clock.getDelta().
```javascript
threeDixie.update( clock.getDelta(), camera );
```

* [**:stars: See the demo :stars:**](https://pagunasa.github.io/tfg-gmj/api/ThreeDixie%20Implementation/index)
* [**:stars: My fully main.js implementation is available here :stars:**](https://github.com/Pagunasa/tfg-gmj/blob/master/api/ThreeDixie%20Implementation/main.js)

<br/>

## <a name="imp_func">Important functions</a>

In this part, you will find some important functions that you maybe need:

### <a name="move">move</a>

```javascript
move( pos, graph_name );
```

This function allows you to move the loaded graphs. Its inputs are:
* pos &rarr; The displacement that will be applied to the system, its expected an array of size 3.
* graph_name &rarr; The name of the graph, if empty will be applied to all graphs.

### <a name="reset_move">resetMove</a>

```javascript
resetMove( graph_name );
```
This function allows you to reset the move of the loaded graphs. Its inputs are:
* graph_name &rarr; The name of the graph, if empty the reset will be applied to all graphs.

### <a name="rotate_x">rotateX</a>

```javascript
rotateX( rad, graph_name );
```
This function allows you to apply a rotation in the X-axis of the loaded graphs. Its inputs are:
* rad &rarr; The angle, in radians, of the rotation.
* graph_name &rarr; The name of the graph, if empty the rotation will be applied to all graphs.

### <a name="rotate_y">rotateY</a>

```javascript
rotateY( rad, graph_name );
```
This function allows you to apply a rotation in the Y-axis of the loaded graphs. Its inputs are:
* rad &rarr; The angle, in radians, of the rotation.
* graph_name &rarr; The name of the graph, if empty the rotation will be applied to all graphs.

### <a name="rotate_z">rotateZ</a>

```javascript
rotateZ( rad, graph_name );
```
This function allows you to apply a rotation in the Z-axis of the loaded graphs. Its inputs are:
* rad &rarr; The angle, in radians, of the rotation.
* graph_name &rarr; The name of the graph, if empty the rotation will be applied to all graphs.

### <a name="scale">scaleXYZ</a>

```javascript
scaleXYZ( scale, graph_name );
```
This function allows you to apply a scale in the XYZ-axis of the loaded graphs. Its inputs are:
* scale &rarr; The scale, is expected an array of length 3.
* graph_name &rarr; The name of the graph, if empty the scale will be applied to all graphs.

### <a name="reset_transforms">resetTransforms</a>

```javascript
resetTransforms( graph_name );
```
This function allows you to reset all the transformations applied to the loaded graphs. Its inputs are:
* graph_name &rarr; The name of the graph, if empty the rotation will be applied to all graphs.

