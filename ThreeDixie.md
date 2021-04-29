The official support for Three.js allows a cleanly and easily way to import your particles.

## Content
* [Instalation](#instalation)
* [Implementation](#implementation)
* [Important functions](#imp_func)

## <a name="instalation">Instalation</a>
You have to add to your three.js environment two files dixieAPI.js and threeDixie.js, you can find dixieApi.js [here](https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/dixieApi.js) and threeDixie.js [here](https://github.com/Pagunasa/tfg-gmj/blob/Dixie-Trails%26Animations/api/ThreeDixie.js).

In order to work properly threeDixie imports OBJLoader, an external module for load obj. So in order to include it properly, you must use the following structure:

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
import { ThreeDixie } from "ThreeDixie.js"
```

## <a name="implementation">Implementation</a>
The implementation is very straightforward, with only four lines you'll be able to start rendering your particles.

Inside your init function you have to create a ThreeDixie object, pass the scene and then use this object to load the graph:

´´´javascript
let threeDixie = new ThreeDixie( scene );
threeDixie.load( graph_url, graph_directory, graph_name, position )
´´´

Inside the threeDixie load function you have to pass:
* graph_url &rarr; Where the JSON file is saved.
* graph_directory &rarr; Where is the main folder where the mesh and atlas folder is saved.
* graph_name &rarr; With which name you want to save the graph, if empty a default name will be set.
* position &rarr; In which position you want to set the graph, if empty will be the one defined in the editor.

It's important to disable the three.js option that automatically sorts the objects, so when you create your renderer you must do this:

´´´javascript
renderer.sortObjects = false;
´´´

And the last line you have to write is inside the renderer animation:

```javascript
threeDixie.update( dt, camera );
```
Where his inputs are:
* dt &rarr; The time passed, in ms, until the last frame.
* camera &rarr; The camera that you're using.

If you don't know how to get the dt, I recommend you to use THREE.Clock(). In your init you create it:

```javascript
//Initialize and start the clock
clock = new THREE.Clock();
clock.start();
```

And inside animation, when you call the update function you can directly put clock.getDelta().


## <a name="imp_func">Important functions</a>
