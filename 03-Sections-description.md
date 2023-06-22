# CameraFPS
Sets the camera position (type: FPS). This camera is like an FPS game: The camera target is calculated just with the Euler angles, a section example could be:
```
; CameraMode
; 0=Free Camera: only works in debug mode -> Use "Space" to capture camera file
; 1=Only spline: Reads only spline file, formulas are ignored
; 2=Only formulas: Reads only formulas, spline file is ignored
; 3=Spline+Formulas: Combine spline and formula: For example, you can define a spline, and modify the path via formulas (for example, to sync with the beat)
fCameraMode 0

; Spline file that defines the camera movement
cCameraFile /pool/cameras/camera_fps.cam

; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=cPosX;	PosY:=cPosY;	PosZ:=cPosZ;
sValues UpX:=cUpX;	UpY:=cUpY;	UpZ:=cUpZ;
sValues Yaw:=cYaw;	Pitch:=cPitch;	Roll:=cRoll;	Fov:=cFov+15*sin(beat0);
sValues Near:=cNear;	Far:=cFar;
```
* `fCameraMode`: allows to change the camera behaviour: using a free mode, using the spline file, using only formulas, or both
* `cCameraFile`: allows to define the spline file that the camera should follow (these files can be created in debug mode, by pressing `space` on the engine)
* Camera formulas allow to modify the camera parameters. You can set values manually, or you can modify the current camera path specified by the spline file by uing the variables "cPosX/cPosY/cPosZ/etc...". Some examples:

Example of absolute values:
```
; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=2*sin(t);	PosY:=0;	PosZ:=15;
sValues UpX:=0;		UpY:=1;		UpZ:=0;
sValues Yaw:=-90;	Pitch:=0;	Roll:=0;	Fov:=45;
sValues Near:=0.1;	Far:=1000;
```
Example when only modifying the current path given by a spline (in this example we are modifying the `Fov` based on the `beat0`):
```
; Camera formulas
sValues PosX:=cPosX;	PosY:=cPosY;		PosZ:=cPosZ;
sValues UpX:=cUpX;	UpY:=cUpY;		UpZ:=cUpZ;
sValues Yaw:=cYaw;	Pitch:=cPitch;		Roll:=cRoll;	Fov:=cFov+15*sin(beat0);
sValues Near:=cNear;	Far:=cFar;
```
# CameraTarget
Sets the camera position (type: Target). This camera needs a camera position and a target position (lookAt). The Euler angles can be used optionally as distortion (for example, for "shaking" the camera). A section example could be:

```
; CameraMode
; 0=Free Camera: only works in debug mode -> Use "Space" to capture camera file
; 1=Only spline: Reads only spline file, formulas are ignored
; 2=Only formulas: Reads only formulas, spline file is ignored
; 3=Spline+Formulas: Combine spline and formula: For example, you can define a spline, and modify the path via formulas (for example, to sync with the beat)
fCameraMode 0

; Spline file that defines the camera movement
cCameraFile /pool/cameras/camera_target.cam

; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=cPosX;		PosY:=cPosY;		PosZ:=cPosZ;
sValues TargetX:=cTargetX;	TargetY:=cTargetY;	TargetZ:=cTargetZ;
sValues Yaw:=cYaw;		Pitch:=cPitch;		Roll:=cRoll;	Fov:=cFov+15*sin(beat0);
sValues Near:=cNear;		Far:=cFar;
```
* `fCameraMode`: allows to change the camera behaviour: using a free mode, using the spline file, using only formulas, or both
* `cCameraFile`: allows to define the spline file that the camera should follow (these files can be created in debug mode, by pressing `space` on the engine)
* Camera formulas allow to modify the camera parameters. You can set values manually, or you can modify the current camera path specified by the spline file by uing the variables "cPosX/cPosY/cPosZ/etc...". Some examples:

Example of absolute values:
```
; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=2*sin(t);	PosY:=0;	PosZ:=15;
sValues TargetX:=0;	TargetY:=0;	TargetZ:=0;
sValues Yaw:=-90;	Pitch:=0;	Roll:=0;	Fov:=45;
sValues Near:=0.1;	Far:=1000;
```
Example when only modifying the current path given by a spline (in this example we are modifying the `Fov` based on the `beat0`):
```
; Camera formulas
sValues PosX:=cPosX;		PosY:=cPosY;		PosZ:=cPosZ;
sValues TargetX:=cTargetX;	TargetY:=cTargetY;	TargetZ:=cTargetZ;
sValues Yaw:=cYaw;		Pitch:=cPitch;		Roll:=cRoll;	Fov:=cFov+15*sin(beat0);
sValues Near:=cNear;		Far:=cFar;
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

**Matrix data:**
* `uniform mat4 projection`: Projection matrix
* `uniform mat4 view`: View matrix
* `uniform mat4 model`: Model matrix
* `uniform mat4 prev_projection`: Frame -1 (previous) Projection matrix. Required by MotionBlur shader
* `uniform mat4 prev_view`: Frame -1 (previous) View matrix. Required by MotionBlur shader
* `uniform mat4 prev_model`: Frame -1 (previous) Model matrix. Required by MotionBlur shader
* `uniform mat4 lightSpaceMatrix`: Light0 Space Matrix. Useful for ShadowMapping shaders

**Material data:**
* `uniform vec3 Material.Ka`: Ambient color of our 3dModel
* `uniform vec3 Material.Ks`: Specular color of our 3dModel
* `uniform float Material.KsStrenght`: Specular strenght of our 3dModel
* `uniform vec3 Material.Kd`: Diffuse color of our 3dModel
* `uniform sampler2D texture_diffuseX`: Diffuse texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_specularX`: Specular texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_ambientX`: Ambient texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_heightX`: Height texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_normalX`: Normal texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_emissiveX`: Emissive texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_roughnessX`: Roughness texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_shininessX`: Shininess texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_ambientoclussionX`: Ambient Oclussion texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_metalness`: Metalness texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_unknownX`: Unknown texture (X is a number that goes from 1 to N)
* `uniform sampler2D texture_noneX`: None texture (X is a number that goes from 1 to N)

You can also send variables and samplers manually by using the "SHADER VARIABLE" section, as described [here](https://github.com/Spontz/Phoenix/wiki#using-texture-variables-sampler2d), but with one consideration: if you are describing a `sampler2D` for example a shadowMap and you want to load the input from the FBO 1, you will do something like this:

`uniform sampler2D shadowMap fbo1` --> This will map the `shadowMap` variable of the shader to the fbo1

# DrawSceneMatrix
It draws several instances of the same 3D model, by using another 3D model as "reference". It captures the vertex of the reference model, and on each vertex, draws a 3D model.
Essentially, uses the sames parameters as the [drawScene section](https://github.com/Spontz/Phoenix/wiki/Sections-description#drawscene), but with a reference model. The 2 models are specified in the SPO file:
```
; Reference Scene (it will be used to capture the 3d vertex, and use those vertices for drawing the model)
sMatrixModelFilePath /pool/models/cube/cube.obj

; Scene to draw on each vertex
sModelFilePath /pool/models/cube/cube.obj
sShaderPath /pool/models/cube/basic.glsl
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
; Shader path
sShaderPath /pool/shaders/drawParticles/drawParticles.glsl

; Particle number
fNumParticles 3000
```
Then you need to position the particle system by using the following parameters:
```
; Particle System Positioning
; ***************************************************
; Translation
string tx:=0; ty:=0; tz:=0;
; Rotation
string rx:=0; ry:=0; rz:=0;
; Scale
string sx:=1; sy:=1; sz:=1;
```
Then the Particles initial data, you can use the following constants in your formulas:
* `nPart`: Total Number of particles
* `nP` : Number of particle
```
; Particles data
; ***************************************************
; Particles Initial position
string px:=0;py:=0;pz:=-nP*2; // Here we can see that we use 'nP' to sort the particles in the "Z" axis

; Particles Initial color (0 to 1)
string cr:=1;cg:=1;cb:=1;ca:=1;

; Particles Lifetime (seconds)
string pLife:=1;
```
And finally specify the Shader Variables:
```
; Shader Variables
; ***************************************************
uniform float fTime v1:=t;
uniform float fParticleSize v1:=1;
uniform sampler2D partTexture /resources/textures/dust.png
```
As you can see in the example shader below, by using some internal variables (like `ID` in the layout), which are already defined by the section and automatically send to the shader, you can play with your particles and move them around.

The parameters that are sent automatically to the shader are:
* `layout (location = 0) in int Type`: All are Emitters by default
* `layout (location = 1) in int   ID`: ID of the particle: from 0 to `nPart`
* `layout (location = 2) in vec3 InitPosition`: Inital position defined by the section
* `layout (location = 3) in vec3 Randomness`: Ramdom vec3 vector, individual by section and auto-generated by the section
* `layout (location = 4) in vec4 InitColor`: Initial color defined by the section
* `layout (location = 5) in float Life`: Initial life defined by the section

* `uniform mat4 m4ViewModel`: View x Model matrix
* `uniform float m4Projection`: Projection matrix

Shader example:
```
#type vertex
#version 440 core
layout (location = 0) in int   Type;
layout (location = 1) in int   ID;
layout (location = 2) in vec3  InitPosition;
layout (location = 3) in vec3  Randomness;
layout (location = 4) in vec4  InitColor;
layout (location = 5) in float Life;

uniform mat4 m4ViewModel; // view x Model matrix
uniform float fTime;

out VS_OUT {
	flat int ID;
	vec4	 Color;
	vec4	 Position;
} vs_out;

void main(void) {
	vs_out.ID = ID;
	vs_out.Color = InitColor;
	vec3 newPos = InitPosition + vec3(0.0, 0.0, 5.0) * fTime;
	vs_out.Position = m4ViewModel * vec4(newPos, 1.0);
}

#type geometry
#version 440 core

layout(points) in;
layout(triangle_strip) out;
layout(max_vertices = 4) out;

uniform mat4 m4Projection;
uniform float fParticleSize;
uniform float fTime;

// Info from the VS
in VS_OUT {
	flat int	ID;
	vec4		Color;
	vec4		Position;
} gs_in[];

// Info sent to FS
out GS_OUT {
	flat int	ID;
	vec4		Color;
	vec2		TexCoord;
} gs_out;


vec2 rotateMat(vec2 v, mat2 m) {
return m*v;
}

void main() {
vec4 P = gs_in[0].Position;
float angle = 100.0*gs_in[0].ID*3.14/180.0;

// Calculate the rotation Matrix
mat2 mRot = mat2(cos(angle), -sin(angle), sin(angle), cos(angle));
// Apply the rotation to the billboard vertex
vec2 billVa = rotateMat(vec2(-0.5, -0.5) * fParticleSize, mRot); // left-bottom
vec2 billVb = rotateMat(vec2(-0.5,  0.5) * fParticleSize, mRot); // left-top
vec2 billVd = rotateMat(vec2( 0.5, -0.5) * fParticleSize, mRot); // right-bottom
vec2 billVc = rotateMat(vec2( 0.5,  0.5) * fParticleSize, mRot); // right-top


gs_out.ID = gs_in[0].ID;
gs_out.Color = gs_in[0].Color + 0.05*P.z;

    // a: left-bottom
	vec2 va = P.xy + billVa;
	gl_Position = m4Projection * vec4(va, P.zw);
	gs_out.TexCoord = vec2(0.0, 0.0);
	EmitVertex();

	// b: left-top
	vec2 vb = P.xy + billVb;
	gl_Position = m4Projection * vec4(vb, P.zw);
	gs_out.TexCoord = vec2(0.0, 1.0);
	EmitVertex();

	// d: right-bottom
	vec2 vd = P.xy + billVd;
	gl_Position = m4Projection * vec4(vd, P.zw);
	gs_out.TexCoord = vec2(1.0, 0.0);
	EmitVertex();

	// c: right-top
	vec2 vc = P.xy + billVc;
	gl_Position = m4Projection * vec4(vc, P.zw);
	gs_out.TexCoord = vec2(1.0, 1.0);
	EmitVertex();

	EndPrimitive();
}

#type fragment
#version 440 core
layout (location = 0) out vec4 FragColor;

uniform sampler2D partTexture;

in GS_OUT {
flat int ID;
vec4	 Color;
vec2	 TexCoord;
} fs_in;

void main(void) {
	FragColor = texture(partTexture, fs_in.TexCoord) * fs_in.Color;
}
```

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

; Blur shader file
sShaderPath /resources/shaders/sections/efxBloom_blur.glsl

; Bloom shader file
sShaderPath /resources/shaders/sections/efxBloom_bloom.glsl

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

; Blur shader file
sShaderPath /resources/shaders/sections/efxBlur.glsl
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

; efxFader shader file
sShaderPath /resources/shaders/sections/efxFader.glsl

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

sShaderPath /resources/shaders/sections/efxMotionBlur.glsl
```