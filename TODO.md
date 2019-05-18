### Sections
* objectShader: create variables for projection (variable = projPerspective), view (variable = viewCamera) and model (variable = identity), well, model is not needed because is calculated automatically... right?
### Sound
* BASS: implement sound_channels()
* BASS: Implement spectrum analyzer (beat detection)
* Check if BASSDRV->update(); is really needed
### GL Driver
* Implement screenshot fucntionality: GLDRV->screenshot();
* Review Viewport functionality
* Check glDeleteTextures of FBO destructor... needed?
### Kernel
* Implement mouse events (or is already done¿?)
* fbo and texture binding... should we control in the manager if the binding is needed?
### Features
* Implement FBO debugging: https://learnopengl.com/In-Practice/Debugging
* Implement Splines support
* Implement Camera manager (does it makes sense?)

***
Done:
### Kernel
* load() returns a boolean to check if it has been properly loaded
### Section: Background
* section optimized
### Features
* Implement networking