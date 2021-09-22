### Top priorities
1. fix particles: fix drawEmitterScene section (draw properly the particles) and drawParticlesXXXX sections (to be able to emit particles)
2. Implement ECS system with YamL support for loading scenes, based on: https://github.com/perefm/EnTT_test
3. New ´renderScene´ section with different rendering pipelines, and all fancy stuff

### Kernel
* Major refactor: Remove all Graphics and Sound singletons, and leave them just as classes from DEMO object
* Create the model instance object based in: https://www.tomdalling.com/blog/modern-opengl/05-model-assets-and-instances/
* Adapt the current "Model Instance" class to draw based on opengl model instancing to model, remove matrices from Model and Mesh classes
* mathDriver: Allow to use constants in Shader math driver
* Add light support to mesh/model classes
* Create a Bone class and remove all bone calculations from "Model" class
### Features
* New section for drawing splines: for a given spline file, it will draw the spline with multiple values: if we want to draw it complete, or just a %, the image to assign to each step, etc...
* Implement Scene section, with a proper rendering pipeline based on ECS system (using EnTT)
### Sections
* drawParticlesScene: Allow to emit particles from each vertex scene
* drawScene: modify `lightSpaceMatrix` so it can send the matrix of several lights (not only light0, which is hardcoded, oh god!)

***
# Done so far:
### GL Driver
* Review Viewport functionality: Not needed to add support to multiple viewports... use FBO's!
### Kernel
* load() returns a boolean to check if it has been properly loaded
* Add support for lighting:
1. Add a Light class like the one we have for the camera
2. Implement a section for modifying the light position and color
3. Add variables in the math library, so any shader can use that light
4. Enable a flag in the section for drawing the light position, so we can see where it is
* skinnedMesh: delete this class
* ParticleSystem: Move the shaders from "resources" to "pool" folder, and specify the shaders in the "particleMatrix" section file, so the particles movement can be defined by editing the shader -> Now it can be specified in the section file
### Sections
* drawScene: enable camera support
* use the class approach used in background section, but for all sections
* Implement efxBlur (based in the 1st pass of efxBloom)
* Video: With full FFMPEG support!
* background: section optimized
* objectShader: section optimized, added shader variables with Expr.Variables support!
Not needed: create variables for projection (variable = projPerspective), view (variable = viewCamera) and model (variable = identity). Variables are inside the section and are calculated automatically.
* drawScene: Support multiple animations
* ObjectAnimShader: Support textured models, merge SkinnedMesh class with Mesh class --> Merged in drawScene section
* objectShader --> delete
* objectAnimShader --> delete
* particleScene: Use the texture for particles in "pool" folder, and remove from "resources"
* ParticleSystem: To implement a new section that just draw emitters, but does not emit anything. The idea is that for this section the emitters position are refreshed on every frame
### Sound
* BASS: implement sound_channels(): Not implemented, not really required
* BASS: Implement spectrum analyzer (beat detection): Not implemented, not really required
* Check if BASSDRV->update(); is really needed? --> Is not needed at all
### Features
* Abstract all engine into "Demo" class, create a new project for runtime and a new project with the scene Editor
* Implement networking
* Implement FBO debugging: Now pressing "F" shows the FBO contents
* Implement Splines support
* Implement Camera manager: Not done, it does not make any sense
* Support uploading shaders, even if has been already loaded (like we do in textures with forceLoad)
* In debug mode, by pressing a key a 3D grid should be drawn, so we can know where is the position of everything