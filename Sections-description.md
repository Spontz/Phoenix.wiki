# DrawImage
Draws a 2D image on screen

The parameters that are sent automatically to the shader are:
* `mat4 projection`: Projection matrix
* `mat4 view`: View matrix
* `mat4 model`: Model matrix
* `sampler2D screenTexture`: texture of our image that want to render

# DrawScene
Draws a 3D scene :)

The parameters that are sent automatically to the shader are:
* `mat4 projection`: Projection matrix
* `mat4 view`: View matrix
* `mat4 model`: Model matrix
* `mat4 prev_projection`: Frame -1 (previous) Projection matrix. Required by MotionBlur shader
* `mat4 prev_view`: Frame -1 (previous) View matrix. Required by MotionBlur shader
* `mat4 prev_model`: Frame -1 (previous) Model matrix. Required by MotionBlur shader
* `mat4 lightSpaceMatrix`: Light0 Space Matrix. Useful for ShadowMapping shaders
* `vec3 color_ambient`: Ambient color of our 3dModel
* `vec3 color_specular`: Specular color of our 3dModel
* `float strenght_specular`: Specular strenght of our 3dModel
* `vec3 color_diffuse`: Diffuse color of our 3dModel
* `sampler2D texture_diffuseX`: Diffuse texture (X is a number that goes from 1 to N)
* `sampler2D texture_specularX`: Specular texture (X is a number that goes from 1 to N)
* `sampler2D texture_normalX`: Normal texture (X is a number that goes from 1 to N)
* `sampler2D texture_heightX`: Height texture (X is a number that goes from 1 to N)
* `sampler2D texture_unknownX`: Unknown texture (X is a number that goes from 1 to N)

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

# DrawSkybox
Draws a skybox

The parameters that are sent automatically to the shader are:
* `mat4 projection`: Projection matrix
* `mat4 view`: View matrix
* `mat4 model`: Model matrix
* `samplerCube skyBox`: textures containing the skybox

# DrawVideo
Draws a video, and we can use a shader as a post-production effect

The parameters that are sent automatically to the shader are:
* `mat4 model`: Model matrix
* `sampler2D screenTexture`: The frame that we are rendering

# efxBloom
Draws a Bloom effect

The parameters that are sent automatically to the shader are:

**For the Blur shader:**

* `float blurAmount`: Amount of blur to use
* `sampler2D image`: texture to blur

**For the Bloom shader:**

* `sampler2D scene`: scene to draw
* `sampler2D bloomBlur`: filtered scene to apply Bloom effect