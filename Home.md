# Welcome to the WFX wiki!

## WTF is WFX!?
Wezu Effects (or WFX) is a GPU particle rendering system for the Panda3D game engine. It is designed to be a replacement for the build-in Panda3D particle system, but without mimicking the interface of that system.   

The system was designed with the following goals:
* Make use of the GPU to render big amounts of particles faster then using the CPU
* Make the system compatible with OpenGL 3.1 hardware/drivers 
* Use animated textures
* Have movable emitters 
* Loading particles from a single file 
* An editor capable of saving particle systems to a file
* Be able to change the size and mass of particles over the particle life (not just a start and end value) 
* Easy to use global and per particle forces
* Attract (a gravity-like force), repel (a anti-gravity-like force) **(not implemented and it may stay that way!)** 
* Make the particles collidable with the environment **(not implemented yet!)** 

##How it works?

The system has two pools of vertices, one for additive blending and one for alpha blending, so only 2 geoms are used to render all the particles (1 geom if all particles use the same blend mode). Each vertex is rendered as a point, the value for the size and position and life of the point is taken from a floating point texture in the vertex shader (gl_VertexID is used to index into the textures), then the fragment shader uses gl_FragCoord, the size of the screen (supplied as a uniform shader input) and the on-screen position of the point to generate UVs. Based on the 'life' variable and another texture input the fragment shader also moves the UVs to animate the particle texture. 

The texture holding the position and current life of particles is updated in a series of 3 offscreen buffers. Multiple buffers are needed because without image load/store functionality (OpenGL 4.x) one can't read from and write to the same texture, so one texture must always be an 'input' texture and one an 'output'. The third texture is needed because the system needs the position of each particle from the last two frames to calculate velocity. The buffers are joggled in a very clever way (if I dare to say so myself) and only updated once every 1/60 of a second (while the whole scene may be rendered at 400+ fps).