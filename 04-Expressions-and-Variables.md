# Engine expressions and variables
## Expressions
We added an expression evaluator in the engine, that can be used in the "expression blocks", for example:

```
[expression:run]
tx:=0;ty:=-1.75;tz:=0;
```

Also, you can use the expression evaluator in the "shader blocks", for exmaple:

```
[shader]
path /pool/some/shader/path.glsl
uniform float scale v1:=1+0.25*beat;
uniform vec3 color v1:=1.0;v2:=1+5.0*beat;v3:=1.0;
```

## Considerations when writing expressions

* Equal (=) is written like this: `:=`, for example: `uniform float scale v1:=10*beat;`
* At the end of any formula, we should write a semicolon `;`, for example: `uniform float scale v1:=10*beat;`
* If you want to write multiple formulas, split them also with semicolon `;`, for example: `uniform vec3 rotation v1:=90*sin(t); v2:=0; v3:=180*cos(t);`
* A complete description of the formulas can be found here: https://archive.codeplex.com/?p=fastmathparser

## Variables

For shaders, the variables that are sent to the shader are named: `v1`,`v2`,`v3` and `v4`
The other variables that are "built in", and can be used anytime are:

* `t` Time of the section in seconds
* `tend` Section time end
* `tdemo` Time of the demo in seconds
* `beat` Beat detection of the music. Value goes from 0.0 to 1.0.
* `low_freq_level` Low frequencies detected level (below 400Hz). Value goes from 0.0 to 1.0.
* `mid_freq_level` Mid frequencies detected level (from 400Hz to 2kHz). Value goes from 0.0 to 1.0.
* `high_freq_level` High frequencies detected level (2kHz and up). Value goes from 0.0 to 1.0.
* `fps` FPS of the demo

Multipurpose variables:

* `var[0 to 9]` Can be used as a multipurpose variable. Each variable stores a float value
Multipurpose variables can be shared between sections. For example, you can set a value in "var1" and then read that value in another section. You can change the variable values by using the ["setExpression" section](https://github.com/Spontz/Phoenix/wiki/03.06.-Formula-and-variable-sections#setexpression).

Camera data:

* `cam_pos[X/Y/Z]` Position of the camera (X/Y/Z)
* `cam_up[X/Y/Z]` Up vector of the camera (X/Y/Z)
* `cam_yaw` Yaw of the camera (degrees)
* `cam_pitch` Pitch of the camera (degrees)
* `cam_roll` Roll value of the camera (degrees)
* `cam_fov` Fov value of the camera (degrees)

Camera data (for model):

In case you are drawing a scene and is modifying the camera (using drawScene* sections), you can use this variable to read the camera values in realtime:

* `modelcam_pos[X/Y/Z]` Position of the model camera (X/Y/Z)
* `modelcam_up[X/Y/Z]` Up vector of the model camera (X/Y/Z)
* `modelcam_yaw` Yaw of the model camera (degrees)
* `modelcam_pitch` Pitch of the model camera (degrees)
* `modelcam_roll` Roll value of the model camera (degrees)
* `modelcam_fov` Fov value of the model camera (degrees)

Lights data:

N = Light number (from 0 to 3)
* `lightN_pos[X/Y/Z]` Light Position (X/Y/Z)
* `lightN_dir[X/Y/Z]` Light Direction (X/Y/Z)
* `lightN_colAmb[R/G/B]` Light Ambient Color (R/G/B)
* `lightN_colDif[R/G/B]` Light Diffuse Color (R/G/B)
* `lightN_colSpc[R/G/B]` Light Specular Color (R/G/B)

Viewport data:

* `vpWidth` Viewport width of the window (in pixels)
* `vpHeight` Viewport height of the window (in pixels)
* `aspectRatio` aspectRatio of the window

Fbo data:

* `fboXWidth` Width in pixels of the fbo X ('X' goes from 0 to 24)
* `fboXHeight` Height in pixels of the fbo X ('X' goes from 0 to 24)

Debug variables (only work when the engine is in debug mode):

* `mouseX`: X coordinates of the mouse when you press right-click. It goes from -0.5 to 0.5
* `mouseY`: Y coordinates of the mouse when you press right-click. It goes from -0.5 to 0.5

## Writing formulas for shaders
### Using simple variables (float, vec2, vec3 and vec4)
If you want to pass some variables to a shader via `float`,`vec2`,`vec3`or `vec4`, the format should be: `uniform float <variable_name> v1:=<value1>;`, or `uniform vec2 <variable_name> v1:=<value1>;v2:=<value2>;`, for example:

`uniform vec3 fill_color v1:=1;v2:=0;v3:=0;`

This will send a variable named `fill_color` with the value of (1,0,0) (red).

`uniform float scale v1:=1+0.1*beat;`

This will send a float variable named `scale` with a variable value, depending on the `beat` of our demo.

### Using texture variables (sampler2D)
In case we want to use a `sampler2D` variable (texture), the format should be: `uniform sampler2D <variable_name> <texture_filename_path>`, for example:

`uniform sampler2D texture_1 /pool/textures/my_texture.jpg`

This will send a texture placed in `/pool/textures/my_texture.jpg` to the variable named `texture_1`.

`uniform sampler2D texture_1 /pool/textures/my_texture.jpg`

`uniform sampler2D texture_2 /pool/textures/my_texture_2.jpg`

In this case we will send 2 textures.

`uniform sampler2D texture_1 fbo2`

In this case we are sending to the shader a texture named `texture_1` with the content of the `fbo` number 2

#### Using fbo's with multiple attachments
If we are using an `fbo` with more than one attachment, we don't need to do anything in the script, just doing a normal uniform call, the engine will analyze the fbo and will send to the shader all the attachments.

`uniform sampler2D screenTexture fbo0`

Let's imagine that for this example, the `fbo0` is composed with 3 attachments, all this 3 attachments will be sent to the shader. In order to access the 3 attachemnts in the shader, we must define the variable `screenTexture` in our shader with 3 slots:

`uniform sampler2D screenTexture[3];`

And then access the different attachments by using the different elements of the array, for example, here we are accessing the second attahcment:

`vec4 tmp = texture(screenTexture[1], TexCoords.xy);`

#### Using fbo's with multiple attachments: Send only specific attachments
In case you want to use only specific attachments of the fbo to the shader you can use the property `ATTACHMENTS::X`, being `x` the number of attachments to send. For example, if we want to send only the first 2 fbo attachments, we should write in our script:

`uniform sampler2D screenTexture fbo0 ATTACHMENTS::2`

Then we can define the fbo in our shader like always:

`uniform sampler2D screenTexture[2];`

And in the shader you will have the 2 attachments in `screenTexture[0]` and `screenTexture[1]` variables.

In case you want to use only one of the attachments of the FBO you must use the `ATTACHMENT:n` property, for example, to use the second attachment of the fbo to the shader you can use `ATTACHMENT:2`, like this:

`uniform sampler2D screenTexture fbo0 ATTACHMENT:2`

In this particular case, the variable will be sent to the shader without brackets (`[]`), meaning that the variable should be defined like

`uniform sampler2D screenTexture;`

And in the shader you will have the attachment in the variable `screenTexture`.

#### Defining texture properties (only for images)
For physical textures (images, not fbo's) we can define specific properties to play around. The properties are optional and are defined at the end, separated by spaces:

`uniform sampler2D texture_1 /pool/textures/my_texture.jpg PROPERTY_A PROPERTY_B`

for example:

`uniform sampler2D texture_1 /pool/textures/my_texture.jpg FLIP:TRUE FILTER:NONE`

This means that the texture will be loaded flipped (upside-down) and without using the OpenGL linear filter

The possible Texture property values are:
* `FLIP:TRUE` Image is loaded upside down (default)
* `FLIP:FALSE` Image is loaded as it is
* `FILTER:LINEAR` Use the OpenGL Linear filter (default)
* `FILTER:NONE` Do not use any image filter

## Using cubemaps variables (samplerCube)
In case we want to use a samplerCube variable (cubemap), the format should be: uniform samplercube <variable_name> <cubemap_path>, for example:

`uniform samplerCube skybox /pool/cubemaps/skybox`

Please note that the `skybox` name is a folder, and inside this folder we should have 6 files, with the following name and format: "right.jpg","left.jpg","top.jpg","bottom.jpg","front.jpg","back.jpg". This names cannot be changed, otherwise the engine will throw an error.

#### Defining cubemap properties
We can define specific properties to play around. The properties are optional and are defined at the end, separated by spaces:

`uniform samplerCube skybox /pool/cubemaps/skybox PROPERTY_A`

for examaple:

`uniform samplerCube skybox /pool/cubemaps/skybox FLIP:TRUE`

This means that the skybox will be loaded flipped (upside-down).

The possible Cubemap property values are:
* `FLIP:TRUE` Images are loaded upside down (default)
* `FLIP:FALSE` Images are loaded as it is