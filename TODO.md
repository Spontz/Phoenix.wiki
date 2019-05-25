### GL Driver
* Implement screenshot fucntionality: GLDRV->screenshot();
* Check glDeleteTextures of FBO destructor... needed?
### Kernel
* Implement mouse events (or is already done¿?)
* fbo and texture binding... should we control in the manager if the binding is needed?
### Features
* Implement Splines support
* Implement Camera manager (does it makes sense?)

***
Done:
### GL Driver
* Review Viewport functionality: Not needed to add support to multiple viewports... use FBO's!
### Kernel
* load() returns a boolean to check if it has been properly loaded
### Sections
* background: section optimized
* objectShader: section optimized, added shader variables with Expr.Variables support!
Not needed: create variables for projection (variable = projPerspective), view (variable = viewCamera) and model (variable = identity). Variables are inside the section and are calculated automatically.
### Sound
* BASS: implement sound_channels(): Not implemented, not really required
* BASS: Implement spectrum analyzer (beat detection): Not implemented, not really required
* Check if BASSDRV->update(); is really needed? --> Is not needed at all

### Features
* Implement networking
* Implement FBO debugging: Now pressing "F" shows the FBO contents