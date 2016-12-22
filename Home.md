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

##How to use it?

The system is written in Python (and GLSL) and you will need a development build of Panda3D (one that supports ShaderAttrib.F_shader_point_size), get it here: [Panda3D on GitHub](https://github.com/panda3d/panda3d). If you're reading this after version 1.9.3 or 1.10 of Panda3D has been released, then just get it from the Panda3D download page [here](https://www.panda3d.org/download.php?sdk)

To use WFX in your own scripts just import the Wfx class, you also need to have the 'wfx_shaders' folder with all its files:

    from wfx import Wfx

    particle=Wfx()
    particle.load('some_file.wfx') #load particles form a file
    particle.start() #start the simulation
    #set a global (gravity?) force
    particle.global_force=Vec3(0,0,-1) #new way to do it
    #particle.set_global_force(Vec3(0,0,-1)) #ugly way to do it
    #link a NodePath with a emitter id
    particle.emitters[0].node=some_node
    #set a local force on particles with id=1
    particle.emitters[1].force=Vec3(2, 0.5, -0.1)
    #disable particles with a emitter id =3
    particle.emitters[3].active=False

Take a look inside wfx.py for a handful of usable functions, all the functions meant for end users are commented, Avoid using functions starting with a underscore ( like _make_points())... or use them if you feel like it, I'm a wiki not a cop.

##The editor

The hardest part of making good looking particles is... well making the particles. WFX comes with a editor that should make it a bit easier. The editor is still in development, more informations on how to use will fallow. Soon. Have some screenshots of it while you wait.
![setup](https://github.com/wezu/p3d_gpu_particle/raw/master/editor/manual/config.png)
![main panel](https://github.com/wezu/p3d_gpu_particle/raw/master/editor/manual/main_panel.png)
![curve editor](https://github.com/wezu/p3d_gpu_particle/raw/master/editor/manual/curve.png)
![texture editor](https://github.com/wezu/p3d_gpu_particle/raw/master/editor/manual/texture.png)

