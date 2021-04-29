On this page, I'm going to explain all the implemented nodes. In total there are a set of six principal classes.

**NOTE:** If you have doubts while working you can just make a double left-click on the node and all his information will be displayed. To see information about his properties just hover it and a panel with a description will be showed.

## Contents

* [Basic](#basic)
	 * [Constant Number](#c_number)
	 * [Random Number](#r_number)
	 * [Load Texture](#l_text)
	 * [Load Mesh](#l_mesh)
	 * [Equation](#equation)
	 * [Vector 2](#vector_2)
	 * [Vector 3](#vector_3)
	 * [Vector 4](#vector_4)
	 * [Color Picker](#color_picker)
* [Spawn](#spawn)
	 * [Emitter](#emitter)
	 * [Sub Emitter](#sub_emitter)
* [Init](#init)
	 * [Initialize Particles](#init_particles)
	 * [Particle Data](#p_data)
* [Forces](#forces)
	 * [Gravity](#gravity)
	 * [Vortex](#vortex)
	 * [Magnet Point](#magnet_point)
* [Conditions](#conditions)
	 * [Create Condition](#c_conditions)
	 * [Merge Conditions](#m_conditions)
* [Modify](#modify)
	 * [Modify Property](#m_property)

<br/>

## <a name="basic">Basic</a>

This class covers all the _'basic'_  operations like define numbers, vectors, load textures...

### <a name="c_number">Constant Number</a>
This node allows you to create a constant number.

| Properties    | Outputs  |
|--|--|
| number &rarr; The value of the number. | Number &rarr; The value of the number. |

### <a name="r_number">Random Number</a>
This node allows you to create a random number. The random number will be changed every frame.

| Inputs | Properties| Outputs |
|--|--|--|
| Min Value &rarr; The minimum value of the number. | min &rarr; The minimum value of the number. | Number &rarr; The value of the random number. |
| Max Value &rarr; The maximum value of the number. | max &rarr; The maximum value of the number. | |

### <a name="l_text">Load Texture</a>
This node allows you to load a default texture for the particles of a system or load a custom one from local in that case, you will have to save it because the next time you load the graph, you will need it. Instead of loading a normal texture, atlas and animated textures are supported.

| Properties | Outputs |
|--|--|
| default_texture &rarr; If a default texture is loaded, then his name will be saved here. | Texture &rarr; The texture object. |
| subtextures &rarr; This is to know if the loaded texture is an atlas of textures. |  |
| textures_x &rarr; The number of textures in the x coordinate of the atlas. |  |
| textures_y &rarr; The number of textures in the y coordinate of the atlas. |  |
| animated &rarr; This is to know if the loaded texture is an animated texture. |  |
| anim_loop &rarr; This option enables the possibility to create a loop of the animation. |  |
| anim_duration &rarr; If the anim_loop is true, then you can say how many seconds this animation lasts. |  |

### <a name="l_mesh">Load Mesh</a>
This node allows you to load a default mesh or load from the internet using an URL. In that case, you will have to save it because the next time you load the graph, you will need it.

| Inputs | Properties| Outputs |
|--|--|--|
| Position &rarr; The position of the mesh. | name &rarr; If a default mesh is loaded, then his name will be saved here. | Mesh &rarr; The mesh object. |
| Scale &rarr; The scale in the components xyz of the mesh. |  position &rarr; The position of the mesh.| |
| Rotation &rarr; The rotation, in degrees, in the components xyz of the mesh. | scale &rarr; The scale in the components xyz of the mesh. | |
| Color &rarr; The color of the mesh. | rotation &rarr; The rotation, in degrees, in the components xyz of the mesh. | |
| | color &rarr; The color of the mesh. | |
| | visibility &rarr; If the mesh is visible. | |

### <a name="equation">Equation</a>
This node allows you to create an equation adding points when you click on the black canvas and move them by dragging it. The equation can be used for the modify property node instead of the linear one. A point on the top equals the value to achieve and, on the bottom, the original one.

| Properties | Outputs |
|--|--|
| curve_points &rarr; The points of the equation. | Equation &rarr; The equation object. |

### <a name="vector_2">Vector 2</a>
This node allows you to create a vector of two components.

| Inputs | Properties| Outputs |
|--|--|--|
| X &rarr; The value of the x component. | x &rarr; The value of the x component. | Vec2 &rarr; The vector 2 filled. |
| Y &rarr; The value of the y component. | y &rarr; The value of the y component. | |
 
### <a name="vector_3">Vector 3</a>
This node allows you to create a vector of three components.
| Inputs | Properties| Outputs |
|--|--|--|
| X &rarr; The value of the x component. | x &rarr; The value of the x component. | Vec3 &rarr; The vector 3 filled. |
| Y &rarr; The value of the y component. | y &rarr; The value of the y component. | |
| Z &rarr; The value of the z component. | z &rarr; The value of the z component. | |

### <a name="vector_4">Vector 4</a>
This node allows you to create a vector of four components.
| Inputs | Properties| Outputs |
|--|--|--|
| X &rarr; The value of the x component. | x &rarr; The value of the x component. | Vec4 &rarr; The vector 4 filled. |
| Y &rarr; The value of the y component. | y &rarr; The value of the y component. | |
| Z &rarr; The value of the z component. | z &rarr; The value of the z component. | |
| W &rarr; The value of the w component. | w &rarr; The value of the w component. | |

### <a name="color_picker">Color Picker</a>
This node allows you to create an RGBA color.

| Properties    | Outputs  |
|--|--|
| color &rarr; The RGBA components of the color. | Color &rarr; The color object. |

<br/>

## <a name="spawn">Spawn</a>
This class manage the nodes for spawn particles.

### <a name="emitter">Emitter</a>
This node allows defining some default values for the particle system.

| Inputs | Properties| Outputs |
|--|--|--|
| Max particles &rarr; Maximum number of particles allowed. | max_particles &rarr; Maximum number of particles allowed. | Emitter &rarr; The emitter object. |
| Spawn rate &rarr; How many particles are spawned every frame or time between waves. | spawn_rate &rarr; How many particles are spawned every frame or time between waves. | |
| Particles per wave &rarr; How many particles are spawned per wave. | particles_per_wave &rarr; How many particles are spawned per wave. | |
| Color &rarr; The color of the emitter. | origin &rarr; The origin of the particles. Can be a point or a mesh. | |
| Position &rarr; The origin of the particles in point mode. | position &rarr; The origin of the particles in point mode. | |
| | color &rarr; The color of the emitter. | |
| | show_origin &rarr; Enable/Disable showing the origin of the particles. | |
| | src_bfact &rarr; Source blending factor. | |
| | dst_bfact &rarr; Destination blending factor. | |
| | spawn_mode &rarr; The spawn mode of the system. Can be waves or linear. | |

### <a name="sub_emitter">Sub Emitter</a>
This node allows defining a customizable sub emitter given a system and a condition. The particles will spawn when the condition is meted, by default is when a particle dies.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system parent of the sub emitter. | max_particles &rarr; Maximum number of particles allowed. | Emitter &rarr; The emitter object. |
| Max particles &rarr; Maximum number of particles allowed. | particles_per_wave &rarr; How many particles are spawned per wave. | |
| Particles per wave &rarr; How many particles are spawned per wave. | | |
| Condition  &rarr; Condition when the particles will start to be spawned. | | |

## <a name="init">Init</a>
This class covers all the nodes for set the initial values to the particles.

### <a name="init_particles">Initialize Particles</a>
This node initializes every particle of the emitter or sub emitter, given some particle data in the case that no data is given some default values will be used.

| Inputs |  Outputs |
|--|--|
| Emitter &rarr; The emitter which particles will be initialized. |  Particle system &rarr; The particle system object. |
| Particle data &rarr; The data for initializing the particles. | |

### <a name="p_data">Particle Data</a>
This node allows defining the values of the particles and assigns a texture to them.

| Inputs | Properties| Outputs |
|--|--|--|
| Max speed &rarr; The maximum speed of the particle. | max_speed &rarr; The maximum speed of the particle. | Particle data &rarr; The particle data object. |
| Min speed &rarr; The minimum speed of the particle. | min_speed &rarr; The minimum speed of the particle. | |
| Max life time &rarr; The maximum lifetime of the particle in seconds. | max_size &rarr; The maximum size of the particle. | |
| Min life time &rarr;  The minimum lifetime of the particle in seconds.| min_size &rarr; The minimum size of the particle. | |
| Max size &rarr; The maximum size of the particle. | max_life_time &rarr; The maximum lifetime of the particle in seconds. | |
| Min size &rarr;  The minimum size of the particle. | min_life_time &rarr; The minimum lifetime of the particle in seconds. | |
| Color &rarr; The color of the particle. | color &rarr; The color of the particle. | |
| Texture &rarr; The texture of the particle. | | |

<br/>

## <a name="forces">Forces</a>
Inside this class, they are all the implemented external forces that can be applied to the system.

### <a name="gravity">Gravity</a>
This node creates a global force that affects all the particles of a given system. It will only affect a sub emitter if the connection comes from a init node that initializes his particles.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system in which particles will be affected by the gravity. | direction &rarr; The direction in which the particles will be moved. | Particle system &rarr; The particle system object. |
| Condition &rarr; The condition when the particles will be affected by the gravity.| strength &rarr; The strength that will displace the particles. | |
| Direction &rarr; The direction in which the particles will be moved. | | |
| Strength &rarr; The strength that will displace the particles. | | |

### <a name="vortex">Vortex</a>
This node creates a circular force that affects the particles of a given system depending on how far they are from the origin of the vortex. It will only affect a sub emitter if the connection comes from a init node that initializes his particles.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system in which particles will be affected by the vortex. | position &rarr; The origin of the vortex. | Particle system &rarr; The particle system object. |
| Condition &rarr; The condition when the particles will be affected by the vortex.| angular_speed &rarr; The rotative strength that will displace the particles. | |
| Position &rarr; The origin of the vortex. | scale &rarr; The vortex area of effect. | |
| Angular speed &rarr; The rotative strength that will displace the particles. | color &rarr; The color of the vortex origin. | |
| Scale &rarr; The vortex area of effect. | | |
| Color &rarr; The color of the vortex origin. | | |

### <a name="magnet_point">Magnet Point</a>
This node defines a point that creates a force repelling or attracting the particles of a given system depending on how far they are from their origin. It will only affect a sub emitter if the connection comes from a init node that initializes his particles.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system in which particles will be affected by the magnet point. | position &rarr; The origin of the magnet point. | Particle system &rarr; The particle system object. |
| Condition &rarr; The condition when the particles will be affected by the magnet point.| strength &rarr; The strength that will displace the particles. If is positive will repel and negative attract. | |
| Position &rarr; The origin of the magnet point. | scale &rarr; The magnet point area of effect. | |
|Strength &rarr; The strength that will displace the particles. If is positive will repel and negative attract. | color &rarr; The color of the magnet point origin. | |
| Scale &rarr; The magnet point area of effect. | | |
| Color &rarr; The color of the magnet point. | | |

<br/>

## <a name="conditions">Conditions</a>
This class have nodes for manage the conditions.

### <a name="c_conditions">Create Condition</a>
This node defines a condition and checks for every particle in the system if it's meted. It will only check for a sub emitter particles if the connection comes from a init node that initializes his particles.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system in which the condition will be tested. | system_property &rarr; The tested property of the particle. | Condition &rarr; The condition object. |
| Speed/Life time/Size &rarr; The value we want to use for the check. | condition &rarr; What kind of operator will be used for the check. | |
| | is_one_time &rarr; If only can be meted one time per particle. | |
| |value &rarr; The value we want to use for the check. | |

### <a name="m_conditions">Merge Conditions</a>
This node allows merging two conditions and checks what particles met the new condition.

| Inputs | Properties| Outputs |
|--|--|--|
| Condition 1 &rarr; The first condition to be merged. | merge_mode &rarr; What kind of merge will be used, with And the particle must meet both conditions and with Or just one. | Condition &rarr; The condition object. |
| Condition 2 &rarr; The second condition to be merged. |  | |

<br/>

## <a name="modify">Modify</a>
This class cover all the properties modifications.

### <a name="m_property">Modify Property</a>
This node allows modifying one property of the particles given a condition and an equation. By default, the condition is true for all the particles, and the equation is linear. It will only modify properties for sub emitter particles if the connection comes from a init node that initializes his particles.

| Inputs | Properties| Outputs |
|--|--|--|
| Particle system &rarr; The particle system in which particles will be affected by the modification. | changed_properties &rarr; What property will be changed. | Particle system &rarr; The particle system object. |
| Condition → The condition when the particles will be affected by the modification. | application_mode &rarr; What operation will be done with the new value. | |
| Change equation &rarr; The equation that represents how the particles will change. | modification_mode &rarr; If the property will change along the particle lifetime or depending some times defined manually. | |
| New _whatever_ &rarr; The new value of the property. | user_defined_seconds &rarr; How many seconds until achieving the new value. | | 
| | user_defined_start &rarr; How many seconds until start to make the changes. | |
| | new_value &rarr; The new value of the property. | |
