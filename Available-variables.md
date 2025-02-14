| Section            | Variable Name        | Variable Type       | Description                                                                             |
| ------------------ | -------------------- | ------------------- | --------------------------------------------------------------------------------------- |
| Global             | t                    | Expression Variable | Current time of the section;time is relative to the section                             |
| Global             | tend                 | Expression Variable | Time when the section ends                                                              |
| Global             | tdemo                | Expression Variable | Global demo time                                                                        |
| Global             | fps                  | Expression Variable | FPS of the demo                                                                         |
| Global             | mouseX               | Expression Variable | X value of the mouse position                                                           |
| Global             | mouseY               | Expression Variable | Y value of the mouse position                                                           |
| Global             | var0                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var1                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var2                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var3                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var4                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var5                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var6                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var7                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var8                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | var9                 | Expression Variable | Multipurpose variable                                                                   |
| Global             | beat                 | Expression Variable | Sount output beat detection                                                             |
| Global             | high_freq_sum        | Expression Variable | Sum of high frequency sound output                                                      |
| Global             | mid_freq_sum         | Expression Variable | Sum of mid frequency sound output                                                       |
| Global             | low_freq_sum         | Expression Variable | Sum of low frequency sound output                                                       |
| Global             | cam_posX             | Expression Variable | Current camera position X                                                               |
| Global             | cam_posY             | Expression Variable | Current camera position Y                                                               |
| Global             | cam_posZ             | Expression Variable | Current camera position Z                                                               |
| Global             | cam_upX              | Expression Variable | Current camera up vector X                                                              |
| Global             | cam_upY              | Expression Variable | Current camera up vector Y                                                              |
| Global             | cam_upZ              | Expression Variable | Camera up vector Z                                                                      |
| Global             | cam_yaw              | Expression Variable | Current camera yaw                                                                      |
| Global             | cam_pitch            | Expression Variable | Current camera pitch                                                                    |
| Global             | cam_roll             | Expression Variable | Current camera roll                                                                     |
| Global             | cam_fov              | Expression Variable | Current camera field of view                                                            |
| Global             | vpWidth              | Expression Variable | Viewport Width                                                                          |
| Global             | vpHeight             | Expression Variable | Viewport Height                                                                         |
| Global             | aspectRatio          | Expression Variable | Viewport Aspect Ratio                                                                   |
| Global             | fbo{}Width           | Expression Variable | Fbo {} Widht                                                                            |
| Global             | fbo{}Height          | Expression Variable | Fbo {} Height }                                                                         |
| CameraFPS          | fCameraMode          | Parameter           | Camera Mode (0:Free Camera;1:Only spline;2:Only formulas;3:Spline+Formulas              |
| CameraFPS          | cCameraFile          | Spline              | Spline file that defines the camera movement                                            |
| CameraFPS          | PosX                 | Expression Variable | Camera position in X axis                                                               |
| CameraFPS          | PosY                 | Expression Variable | Camera position in Y axis                                                               |
| CameraFPS          | PosZ                 | Expression Variable | Camera position in Z axis                                                               |
| CameraFPS          | UpX                  | Expression Variable | Up vector in X axis                                                                     |
| CameraFPS          | UpY                  | Expression Variable | Up vector in Y axis                                                                     |
| CameraFPS          | UpZ                  | Expression Variable | Up vector in Z axis                                                                     |
| CameraFPS          | Yaw                  | Expression Variable | Yaw angle                                                                               |
| CameraFPS          | Pitch                | Expression Variable | Pitch angle                                                                             |
| CameraFPS          | Roll                 | Expression Variable | Roll angle                                                                              |
| CameraFPS          | Fov                  | Expression Variable | Fov angle                                                                               |
| CameraFPS          | Near                 | Expression Variable | Near plane distance                                                                     |
| CameraFPS          | Far                  | Expression Variable | Far plane distance                                                                      |
| CameraTarget       | fCameraMode          | Parameter           | Camera Mode (0:Free Camera;1:Only spline;2:Only formulas;3:Spline+Formulas              |
| CameraTarget       | cCameraFile          | Spline              | Spline file that defines the camera movement                                            |
| CameraTarget       | PosX                 | Expression Variable | Camera position in X axis                                                               |
| CameraTarget       | PosY                 | Expression Variable | Camera position in Y axis                                                               |
| CameraTarget       | PosZ                 | Expression Variable | Camera position in Z axis                                                               |
| CameraTarget       | TargetX              | Expression Variable | Camera target in X axis                                                                 |
| CameraTarget       | TargetY              | Expression Variable | Camera target in Y axis                                                                 |
| CameraTarget       | TargetZ              | Expression Variable | Camera target in Z axis                                                                 |
| CameraTarget       | Yaw                  | Expression Variable | Yaw angle                                                                               |
| CameraTarget       | Pitch                | Expression Variable | Pitch angle                                                                             |
| CameraTarget       | Roll                 | Expression Variable | Roll angle                                                                              |
| CameraTarget       | Fov                  | Expression Variable | Fov angle                                                                               |
| CameraTarget       | Near                 | Expression Variable | Near plane distance                                                                     |
| CameraTarget       | Far                  | Expression Variable | Far plane distance                                                                      |
| DrawEmitterScene   | sScene               | String              | 3D model used as reference;each emitter will be placed on the vertex of the given model |
| DrawEmitterScene   | fEmissionTime        | Parameter           | Time between emissions (seconds)                                                        |
| DrawEmitterScene   | fParticleLifetime    | Parameter           | Particles lifetime (seconds)                                                            |
| DrawEmitterScene   | tx                   | Expression Variable | Particle System position X                                                              |
| DrawEmitterScene   | ty                   | Expression Variable | Particle System position Y                                                              |
| DrawEmitterScene   | tz                   | Expression Variable | Particle System position Z                                                              |
| DrawEmitterScene   | rx                   | Expression Variable | Particle System rotation X                                                              |
| DrawEmitterScene   | ry                   | Expression Variable | Particle System rotation Y                                                              |
| DrawEmitterScene   | rz                   | Expression Variable | Particle System rotation Z                                                              |
| DrawEmitterScene   | sx                   | Expression Variable | Particle System scale X                                                                 |
| DrawEmitterScene   | sy                   | Expression Variable | Particle System scale Y                                                                 |
| DrawEmitterScene   | sz                   | Expression Variable | Particle System scale Z                                                                 |
| DrawEmitterScene   | partSpeed            | Expression Variable | Speed variability (it impacts the emission time)                                        |
| DrawEmitterScene   | partRandomness       | Expression Variable | Randomness factor on the generated particles (0 to infnite)                             |
| DrawEmitterScene   | velX                 | Expression Variable | Initial velocity X how particles are emitted                                            |
| DrawEmitterScene   | velY                 | Expression Variable | Initial velocity Y how particles are emitted                                            |
| DrawEmitterScene   | velZ                 | Expression Variable | Initial velocity Z how particles are emitted                                            |
| DrawEmitterScene   | forceX               | Expression Variable | Force X applied to the particles                                                        |
| DrawEmitterScene   | forceY               | Expression Variable | Force Y applied to the particles                                                        |
| DrawEmitterScene   | forceZ               | Expression Variable | Force Z applied to the particles                                                        |
| DrawEmitterScene   | colorR               | Expression Variable | Color Red applied to the particles                                                      |
| DrawEmitterScene   | colorG               | Expression Variable | Color Green applied to the particles                                                    |
| DrawEmitterScene   | colorB               | Expression Variable | Color Blue applied to the particles                                                     |
| DrawEmitterScene   | nE                   | Expression Variable | Current Emitter                                                                         |
| DrawEmitterScene   | TnE                  | Expression Constant | Total number of Emitters                                                                |
| DrawEmitterSceneEx | TBD                  | TBD                 | TBD                                                                                     |
| DrawEmitterSpline  | TBD                  | TBD                 | TBD                                                                                     |
| DrawFbo            | fFboNum              | Parameter           | Framebuffer number to be used                                                           |
| DrawFbo            | fFboAttachment       | Parameter           | Framebuffer attachment number to be used                                                |
| DrawFbo            | fClearScreenBuffer   | Parameter           | Clear the screen buffer before restoring?                                               |
| DrawFbo            | fClearDepthBuffer    | Parameter           | Clear the depth buffer before restoring?                                                |
| DrawFbo2           | fFboNum              | Parameter           | Framebuffer number to be used                                                           |
| DrawFbo2           | fFboAttachment       | Parameter           | Framebuffer attachment number to be used                                                |
| DrawFbo2           | fClearScreenBuffer   | Parameter           | Clear the screen buffer before restoring?                                               |
| DrawFbo2           | fClearDepthBuffer    | Parameter           | Clear the depth buffer before restoring?                                                |
| DrawFbo2           | fFullscreen          | Parameter           | Draw FBO at fullscreen?                                                                 |
| DrawFbo2           | fFitToContent        | Parameter           | Fit to content (keep aspect ratio) or fill the screen?                                  |
| DrawFbo2           | fFilter              | Parameter           | Use bilinear filter?                                                                    |
| DrawFbo2           | tx                   | Expression Variable | FBO position X                                                                          |
| DrawFbo2           | ty                   | Expression Variable | FBO position Y                                                                          |
| DrawFbo2           | tz                   | Expression Variable | FBO position Z                                                                          |
| DrawFbo2           | rx                   | Expression Variable | FBO rotation X                                                                          |
| DrawFbo2           | ry                   | Expression Variable | FBO rotation Y                                                                          |
| DrawFbo2           | rz                   | Expression Variable | FBO rotation Z                                                                          |
| DrawFbo2           | sx                   | Expression Variable | FBO scale X                                                                             |
| DrawFbo2           | sy                   | Expression Variable | FBO scale Y                                                                             |
| DrawFbo2           | sz                   | Expression Variable | FBO scale Z                                                                             |
| DrawImage          | fClearScreenBuffer   | Parameter           | Clear the screen buffer before restoring?                                               |
| DrawImage          | fClearDepthBuffer    | Parameter           | Clear the depth buffer before restoring?                                                |
| DrawImage          | fFullscreen          | Parameter           | Draw Image at fullscreen?                                                               |
| DrawImage          | fFitToContent        | Parameter           | Fit to content (keep aspect ratio) or fill the screen?                                  |
| DrawImage          | fFilter              | Parameter           | Use bilinear filter?                                                                    |
| DrawImage          | tx                   | Expression Variable | Image position X                                                                        |
| DrawImage          | ty                   | Expression Variable | Image position Y                                                                        |
| DrawImage          | tz                   | Expression Variable | Image position Z                                                                        |
| DrawImage          | rx                   | Expression Variable | Image rotation X                                                                        |
| DrawImage          | ry                   | Expression Variable | Image rotation Y                                                                        |
| DrawImage          | rz                   | Expression Variable | Image rotation Z                                                                        |
| DrawImage          | sx                   | Expression Variable | Image scale X                                                                           |
| DrawImage          | sy                   | Expression Variable | Image scale Y                                                                           |
| DrawImage          | sz                   | Expression Variable | Image scale Z                                                                           |
| DrawParticles      | fNumParticles        | Parameter           | Number of particles to generate                                                         |
| DrawParticles      | tx                   | Expression Variable | Particle System position X                                                              |
| DrawParticles      | ty                   | Expression Variable | Particle System position Y                                                              |
| DrawParticles      | tz                   | Expression Variable | Particle System position Z                                                              |
| DrawParticles      | rx                   | Expression Variable | Particle System rotation X                                                              |
| DrawParticles      | ry                   | Expression Variable | Particle System rotation Y                                                              |
| DrawParticles      | rz                   | Expression Variable | Particle System rotation Z                                                              |
| DrawParticles      | sx                   | Expression Variable | Particle System scale X                                                                 |
| DrawParticles      | sy                   | Expression Variable | Particle System scale Y                                                                 |
| DrawParticles      | sz                   | Expression Variable | Particle System scale Z                                                                 |
| DrawParticles      | nPart                | Expression Constant | Total number of particles                                                               |
| DrawParticles      | nP                   | Expression Variable | Current particle number (only changes during section loading time)                      |
| DrawParticles      | px                   | Expression Variable | Particles initial position X                                                            |
| DrawParticles      | py                   | Expression Variable | Particles initial position Y                                                            |
| DrawParticles      | pz                   | Expression Variable | Particles initial position Z                                                            |
| DrawParticles      | cr                   | Expression Variable | Particles initial color R                                                               |
| DrawParticles      | cg                   | Expression Variable | Particles initial color G                                                               |
| DrawParticles      | cb                   | Expression Variable | Particles initial color B                                                               |
| DrawParticles      | ca                   | Expression Variable | Particles initial color A                                                               |
| DrawParticles      | pLife                | Expression Variable | Particles initial lifetime                                                              |
| DrawParticlesFbo   | fFboNumber           | Parameter           | FBO Number                                                                              |
| DrawParticlesFbo   | fFboAttachment       | Parameter           | FBO Attachment                                                                          |
| DrawParticlesFbo   | fFitToContent        | Parameter           | Fit to content (keep aspect ratio) or fill the screen?                                  |
| DrawParticlesFbo   | fParticlesPerEmitter | Parameter           | Number of particles per emitter (each pixel is considered one emitter)                  |
| DrawParticlesFbo   | fParticleLifetime    | Parameter           | Particles Lifetime                                                                      |
| DrawParticlesFbo   | tx                   | Expression Variable | Particle System position X                                                              |
| DrawParticlesFbo   | ty                   | Expression Variable | Particle System position Y                                                              |
| DrawParticlesFbo   | tz                   | Expression Variable | Particle System position Z                                                              |
| DrawParticlesFbo   | rx                   | Expression Variable | Particle System rotation X                                                              |
| DrawParticlesFbo   | ry                   | Expression Variable | Particle System rotation Y                                                              |
| DrawParticlesFbo   | rz                   | Expression Variable | Particle System rotation Z                                                              |
| DrawParticlesFbo   | sx                   | Expression Variable | Particle System scale X                                                                 |
| DrawParticlesFbo   | sy                   | Expression Variable | Particle System scale Y                                                                 |
| DrawParticlesFbo   | sz                   | Expression Variable | Particle System scale Z                                                                 |