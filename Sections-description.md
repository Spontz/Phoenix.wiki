# Camera
Modify the camera position. A section example cound be:
```
; FreeCamera: 0=Using spline file, 1=Free Camera (only works in debug mode)
fFreeCamera 0

; Spline file that defines the camera movement
cCameraFile /pool/cameras/camera.cam

; Camera offset modifiers (optional)
sValues PosX:=0;	PosY:=0;		PosZ:=0;
sValues Yaw:=0;		Pitch:=0;		Zoom:=0;
```
* `fFreeCamera`: allows to set the camera free, or linked to a spline file
* `cCameraFile`: allows to define the spline file that the camera should follow (these files can be created by pressing `space` on the engine)
* Camera offset modifiers are optional formulas that allow to modify the camera parameters, for example, if we want to modify the X position of the camera based on the music beat, we can type: 
```
sValues PosX:=10*beat; PosY:=0; PosZ:=0;
```

# DrawImage
Draws a 2D image on screen

The parameters that are sent automatically to the shader are:
* `uniform mat4 projection`: Projection matrix
* `uniform mat4 view`: View matrix
* `uniform mat4 model`: Model matrix
* `uniform sampler2D screenTexture`: texture of our image that want to render

# DrawScene
Draws a 3D scene :)

The parameters that are sent automatically to the shader are:
* `uniform mat4 projection`: Projection matrix
* `uniform mat4 view`: View matrix
* `uniform mat4 model`: Model matrix
* `uniform mat4 prev_projection`: Frame -1 (previous) Projection matrix. Required by MotionBlur shader
* `uniform mat4 prev_view`: Frame -1 (previous) View matrix. Required by MotionBlur shader
* `uniform mat4 prev_model`: Frame -1 (previous) Model matrix. Required by MotionBlur shader
* `uniform mat4 lightSpaceMatrix`: Light0 Space Matrix. Useful for ShadowMapping shaders
* `uniform vec3 color_ambient`: Ambient color of our 3dModel
* `uniform vec3 color_specular`: Specular color of our 3dModel
* `uniform float strenght_specular`: Specular strenght of our 3dModel
* `uniform vec3 color_diffuse`: Diffuse color of our 3dModel
* `uniform sampler2D texture_diffuseX`: Diffuse texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_specularX`: Specular texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_normalX`: Normal texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_heightX`: Height texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_unknownX`: Unknown texture (X is a number that goes from 1 to N)

You can also send variables and samplers amnually by using the "SHADER VARIABLE" section, as described [here](https://github.com/Spontz/Phoenix/wiki#using-texture-variables-sampler2d), but with one consideration: if you are describing a `sampler2D` for example a shadowMap and you want to link it to a texture unit `2` and loading the input from the FBO 1, you will do something like this:

`uniform sampler2D shadowMap 2 fbo1` --> This will map the `shadowMap` variable of the shader to the fbo1, through Texture Unit number 2

This can work... or not, depending on the number of texture units that the 3d model has, for example, if the 3d model has a diffuse texture, a normal texture and a specular texture, this means that the first 3 texture units are already loaded:
* diffuse texture will be stored in tex unit 0
* normal texture will be stored in tex unit 1
* specular texture will be stored in tex unit 2

So, if you want to send to the shader another texture, you should do it in tex unit 3:

`uniform sampler2D shadowMap 3 fbo1`

How to know the number of texture units needed by a 3d model? Look into the log file, for example:

    Info  [35.4094] Loading mesh: Body
    Info  [35.4096]   The mesh has 1 diffuseMaps
    Info  [35.4096]   The mesh has 0 specularMaps
    Info  [35.4097]   The mesh has 1 ambientMaps
    Info  [35.4097]   The mesh has 1 heightMaps
    Info  [35.4097]   The mesh has 0 normalMaps
    Info  [35.4097]   The mesh has 0 unknownMaps

This means that has 3 texture units (0, 1 and 2), already reserved for the model

# DrawSceneMatrix
It draws several instances of the same 3D model, by using another 3D model as "reference". It captures the vertex of the reference model, and on each vertex, draws a 3D model.
Essentially, uses the sames parameters as the [drawScene section](https://github.com/Spontz/Phoenix/wiki/Sections-description#drawscene), but with a reference model. The 2 models are specified in the SPO file:
```
; Reference Scene (it will be used to capture the 3d vertex, and use those vertices for drawing the model)
sMatrixModelFilePath /pool/models/cube/cube.obj

; Scene to draw on each vertex
sModelFilePath /pool/models/cube/cube.obj
sVShaderPath /pool/models/cube/basic.vert
sFShaderPath /pool/models/cube/basic.frag
```
In the "objects positioning" section we can use `n` as a variable to identify the object that is being drawn (`n` goes from 0 to the number of unique vertices of our reference 3D model).

For instance, in the example below, you can see that the rotation speed is influenced by the number of the element, so, the first element will not be rotated (`n`=0), the second one will be rotated at same speed as `t` (`n`=1), the third one at double speed (`n`=2), and so on:
```
; ******************************************************************
; * OBJECTS POSITIONING (n is used to identify the object to draw) *
; ******************************************************************
; Translation for object n
string tx:=0; ty:=0; tz:=0;
; Rotation for object n
string rx:=0; ry:=180*sin(t*n); rz:=0;
; Scale for object n
string sx:=0.5; sy:=0.5; sz:=0.5;
```
Please note that this `n` variable is also being sent to the shader, so you can use `uniform float n;` in order to use that variable too in your shaders! super fun!!!

# DrawParticles
It draws several particles. The movement, size and color of each particle should be defined in the Vertex/Geometry/Fragment shaders. The shaders and the number of particles to draw are specified in the SPO file like this:
```
; Shaders path
sVShaderPath /pool/shaders/drawParticles/drawParticles.vert
sGShaderPath /pool/shaders/drawParticles/drawParticles.geom
sFShaderPath /pool/shaders/drawParticles/drawParticles.frag

; Particle number
fNumParticles 3000
```
Then you need to position the particle matrix by using the following parameters:
```
; ******************************
; * PARTICLE MATRIX POSITIONING *
; ******************************
; Translation
string tx:=1;ty:=0; tz:=-2;
; Rotation
string rx:=0; ry:=0; rz:=0;
; Scale
string sx:=1; sy:=1; sz:=1;
```
And finally specify the Shader Variables:
```
; **********************
; ** SHADER VARIABLES **
; **********************
uniform float fParticleSize v1:=0.1;
uniform sampler2D partTexture 0 /resources/textures/dust.png
uniform float fParticlesDrawn v1:=999999;
```
In the shaders (normally in the Vertex Shader), you can define the behavior of each individual particle (position, color, etc..), for example, this is a vertex shader:
```
#version 440 core
layout (location = 0) in int ID;

uniform float gTime;
uniform mat4 gModel;
uniform float gNumParticles;

out int ID0;
out vec3 Color0;

#define PI 3.1415926535897932384626433832795

void main(void)
{
	ID0 = ID; // Send the particle ID to Geometry shader
	
	float zero_to_one = ID / gNumParticles;
	float sphere = 2.0* PI * zero_to_one;
	
	// Calculate the color of the particle
	Color0 = vec3(1+sin(((sphere-PI)/2.0)+gTime), 0.0, 0.0);//0.5+0.5*sin(gTime), 1.0);

	// Calculate the new position of the particle
	vec3 new_position = vec3(0.5 * sin(sphere), 1.0 * sin(gTime), 0.5 * cos(sphere));


	gl_Position = gModel * vec4(new_position, 1.0);
}
```
As you can see, by using some internal variables (like `ID` or `gNumParticles`), which are already defined by the section and automatically send to the shader, you can play with your particles and move them around.

The parameters that are sent automatically to the shader are:
* `layout (location = 0) in int ID`: ID of the particle: from 0 to `gNumParticles`
* `uniform float gTime`: Time of the section
* `uniform mat4 gModel`: Model matrix
* `uniform float gNumParticles`: max number of particles

# DrawParticlesScene
Essentially is the same as "DrawParticles" but the number of particles is defined by the number of vertices of the 3D model given, and the initial position of the particles is also the 3D model vertex position.
The only difference is that here we don't specify the number of particles, but the reference 3D model:
```
; Model to place the particles
sModelFilePath /pool/models/anim/anim.md5mesh
```

# DrawEmitterScene
It draws several particle emitters, each emitter will be placed in the vertex of a given 3D model.

The paramters that are automatically sent to the shader are:
* `uniform float gDeltaTime`: DeltaTime (time difference between the current Time and the previous render Time)
* `uniform float gTime`: global Time
* `uniform vec3 force`: Force applied globally to all the particles (for example: Gravity, wind, etc.)
* `uniform sampler1D gRandomTexture`: A random texture (useful for random values)
* `uniform float fEmissionTime`: Time to emit a particle
* `uniform float fParticleLifetime`: Particle Life time

# DrawSkybox
Draws a skybox

The parameters that are sent automatically to the shader are:
* `uniform mat4 projection`: Projection matrix
* `uniform mat4 view`: View matrix
* `uniform mat4 model`: Model matrix
* `uniform samplerCube skyBox`: textures containing the skybox

# DrawVideo
Draws a video, and we can use a shader as a post-production effect

The parameters that are sent automatically to the shader are:
* `uniform mat4 model`: Model matrix
* `uniform sampler2D screenTexture`: The frame that we are rendering

# SetVariable
This section can be used for changing variable values, normally it will be used for changing the multipurpose variables (`var0`, `var1`, ..., `var9`).

An example of a `setVariable` section could be:
```
string var1:=10*sin(t);
string var2:=10*cos(t);
```
This example will store in `var1` the value of `10*sin(t)` so it can be used in any other section. In the same section we can modify as many variables we want, as you can see in the previous example, `var2` has been also modified.

The formulas to be used in this section are using the ExprTK library described [here](http://www.partow.net/programming/exprtk/index.html).

# efxBloom
Draws a Bloom effect. In order to work properly we must render our scene to an FBO with 2 attachments. The attachment 0 should contain the normal scene, and in the attachment 1 we will store the filtered scene with the content that we want to apply the "bloom" effect (the 'brights' scene).

Internally, this section uses 2 different shaders: first we apply a Blur effect to the attachment 1 (the 'brights' scene), and then uses a second shader to combine this blurred image to the original scene (which is stored in attachment 0).

The **first shader (Blur)** sends automatically to the shader the following parameters:
* `uniform sampler2D image`: The image to blur
* `uniform bool horizontal`: Variable that indicates if we want to to horizontal or vertical blur
* `uniform float weight[5]`: heights to apply (in fact, this values are hardcoded in the shader, and does not need to be changed)

The **second shader (Bloom)** sends automatically to the shader the following parameters:

* `uniform sampler2D scene`: The scene image to bloom
* `uniform sampler2D bloomBlur`: The image containing the 'brights' already blurred (from the previous shader)
* `uniform float bloom`: The quantity of bloom to apply
* `uniform float exposure`: The exposure to apply

An example of this section could be:
```
; Clear the screen buffer before restoring? (1=yes, 0=no)
fClearScreenBuffer 1

; Clear the depth buffer after restoring? (1=yes, 0=no)
fClearDepthBuffer 1

; Draws the scene with the bloom effect
; The input FBO must have 2 attachments
; Attachment 0 should contain the normal scene
; Attachment 1 should contain the brights scene
; Final image = Attachment 0 + Blur(Attachment 1)
fFboUnit 4

; Blur amount (10 recommended) - It has performance impacts
string BlurAmount:=10.0;

; Blur shader files
sVShaderPath /resources/shaders/sections/efxBloom_blur.vert
sVShaderPath /resources/shaders/sections/efxBloom_blur.frag

; Bloom shader files
sVShaderPath /resources/shaders/sections/efxBloom_bloom.vert
sVShaderPath /resources/shaders/sections/efxBloom_bloom.frag

; Bloom Shader variables
uniform float bloom v1:=1.0;
uniform float exposure v1:=0.2;
```

# efxBlur
Draws a Blur effect on the specified FBO.

The parameters that are sent automatically to the shader are:
* `uniform sampler2D image`: The image to blur
* `uniform bool horizontal`: Variable that indicates if we want to to horizontal or vertical blur
* `uniform float weight[5]`: heights to apply (in fact, this values are hardcoded in the shader, and does not need to be changed)

An example of this section could be:
```
; Clear the screen buffer before restoring? (1=yes, 0=no)
fClearScreenBuffer 1

; Clear the depth buffer after restoring? (1=yes, 0=no)
fClearDepthBuffer 1

; Fbo unit to apply the effect
fFboUnit 4

; Blur amount (10 recommended) - It has performance impacts
string BlurAmount:=10;

; Blur shader files
sVShaderPath /resources/shaders/sections/efxBlur.vert
sVShaderPath /resources/shaders/sections/efxBlur.frag
```

# efxFader
Fades between 2 colors (in float RGBA format).

The parameters that are sent automatically to the shader are:
* `uniform float blend`: float form 0.0 to 1.0 that indicates the level of blending (0 means that the Origin color is drawn, and 1.0 means that the Destiny color is drawn)
* `uniform vec4 ColorOrigin`: Variable with the Origin color (RGBA format, form 0.0 to 1.0 each variable)
* `uniform vec4 ColorDestiny`: Variable with the Destiny color (RGBA format, form 0.0 to 1.0 each variable)

An example of this section could be:
```
; Draws a quad with the 2 colors specified
; The color of the quad will change from ColorOrigin to ColorDestiny
; For better results, choose the following blend modes:
; SRC_ALPHA - ONE_MINUS_SRC_ALPHA

; efxFader shader files
sVShaderPath /resources/shaders/sections/efxFader.vert
sVShaderPath /resources/shaders/sections/efxFader.frag

; Define the blending to use form color Origin to Destiny (form 0.0 to 1.0)
uniform float blend v1:=0.5+0.5*sin(t*1);

; Define the 2 colors to be mixed
uniform vec4 ColorOrigin v1:=1; v2:=0; v3:=0; v4:=0.5;
uniform vec4 ColorDestiny v1:=0; v2:=1; v3:=0; v4:=0.6;
```

# efxMotionBlur
Draws the scene with the motion blur effect: it blurs the areas where motion is detected. This effect uses an fbo as input, the FBO must have 2 attachments in RGBA_16F format. The attachment 0 should contain the normal scene and the attachment 1 should contain the velocity image (the areas where motion has been detected).

The parameters that are sent automatically to the shader are:
* `uniform sampler2D scene`: normal scene
* `uniform sampler2D velocity`: motion scene
* `uniform float uVelocityScale`: This is needed for adapting the effect to any framerate (uVelocityScale = currentFps / targetFps)

An example of this section could be:
```
; Draws the scene with the motion blur effect
; The input FBO must have 2 attachments
; Attachment 0 should contain the normal scene (format: RGBA_16F)
; Attachment 1 should contain the velocity image (format: RGBA_16F)
; Final image = Attachment 0 + Motion Blur (Attachment 1)
fFboUnit 4

; Scale FPS (recommended values 10 to 60)
fFPSScale 15

sVShaderPath /resources/shaders/sections/efxMotionBlur.vert
sFShaderPath /resources/shaders/sections/efxMotionBlur.frag
```