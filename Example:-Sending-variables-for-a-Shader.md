This example demonstrates how to send variables to a simple shader.

In this example we are going to draw a 3D scene with a shader that renders some lightning. The shader that we will use for drawing our model is the following one:

**Vertex Shader:**
```
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec3 aNormal;
layout (location = 2) in vec2 aTexCoords;
layout (location = 3) in vec2 aTangent;
layout (location = 4) in vec2 aBiTangent;

out vec3 FragPos;
out vec3 Normal;
out vec2 TexCoords;

uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;

void main()
{
	FragPos = vec3(model * vec4(aPos, 1.0));
	Normal = mat3(transpose(inverse(model))) * aNormal;  
	TexCoords = aTexCoords;

	gl_Position = projection * view * vec4(FragPos, 1.0);
}
```
Some notes about this shader:
* All the `layout` variables will be sent automatically by the section `drawScene`of the engine
* The `mat4` variables with the names `model`,`view` and `projection` will be sent automatically also by the section `drawScene` of the engine. All these names are hardcoded in the sections in order to save you time when writing shaders. If you want to see the full list of variable names that you can use in the shader please check the following [link](https://github.com/Spontz/Phoenix/wiki#variables).
* The `out` variables are variables that are calculated in the vertex shader, and then sent to the fragment shader

**Fragment Shader:**
```
#version 330 core
out vec4 FragColor;

in vec3 Normal;  
in vec3 FragPos;  
in vec2 TexCoords;

uniform float ambientStrength;
uniform float specularStrength;
uniform vec3 lightPos; 
uniform vec3 viewPos; 
uniform vec3 lightColor;

uniform sampler2D texture_diffuse1;

void main()
{
	// ambient
	vec3 ambient = ambientStrength * lightColor;

	// diffuse 
	vec3 norm = normalize(Normal);
	vec3 lightDir = normalize(lightPos - FragPos);
	float diff = max(dot(norm, lightDir), 0.0);
	vec3 diffuse = diff * lightColor;

	// specular
	vec3 viewDir = normalize(viewPos - FragPos);
	vec3 reflectDir = reflect(-lightDir, norm);  
	float spec = pow(max(dot(viewDir, reflectDir), 0.0), 32);
	vec3 specular = specularStrength * spec * lightColor;  

	// Calculate the
	vec3 result = (ambient + diffuse + specular) * texture(texture_diffuse1, TexCoords).rgb;
	FragColor = vec4(result, 1.0);
}
```
Some notes about this shader:
* The `out` variable is actually the colot hat we want to draw on screen
* The `in` variables come form the Vertex Shader, and should match the same type and name that we wrote on the vertex shader
* The `uniform` variables are the ones that will come from our section, so, in order to properly run with this shader, we should specify in our section the following parameters:
- [ ] A `float` variable with the ambient color strength
- [ ] A `float` variable with the specular color strength
- [ ] A `vec3` variable (3 floats) with the light position
- [ ] A `vec3` variable (3 floats) with the viewer position (the camera position)
- [ ] A `vec3` variable (3 floats) with the light color component (RGB)

So, when drawing our scene (using the `drawScene` section), we should specify those variables, please see below the content of the section:

**drawScene section content:**
```
sModelFilePath /pool/models/nanosuit/nanosuit.obj
sVShaderPath /pool/models/nanosuit/nanosuitLights.vert
sFShaderPath /pool/models/nanosuit/nanosuitLights.frag

fEnableDepthBufferClearing 0
fEnableDrawWireframe 0

; Bones animation support disabled for this example
fEnableAnimation 0
fAnimationNumber 1
sAnimationTime aTime:=0;

; ***************************************************************************************************
; OBJECT POSITIONING
; With this variables the engine will calculate the projection, view and models matrix for the shader
; ***************************************************************************************************
; Translation for object n
string tx:=0; ty:=-1.75; tz:=0;
; Rotation for object n
string rx:=0; ry:=0; rz:=0;
; Scale for object n
string sx:=0.2; sy:=0.2; sz:=0.2;

; ********************************************************************************
; SHADER VARIABLES
; Any other shader uniform variables used in the shader, should be configured here
; ********************************************************************************
uniform float ambientStrength v1:=0.1;
uniform float specularStrength v1:=0.5+2*beat;
uniform vec3 lightPos v1:=3*sin(t);v2:=2*cos(t);v3:=1; 
uniform vec3 lightColor v1:=1;v2:=1;v3:=1;
uniform vec3 viewPos v1:=cam_posX;v2:=cam_posY;v3:=cam_posZ; 
```

The most relevant lines of this section are the last ones, which are the ones that specify the variables that must be sent to our shader in order to work properly:
```
uniform float ambientStrength v1:=0.1;
uniform float specularStrength v1:=0.5+2*beat;
uniform vec3 lightPos v1:=3*sin(t);v2:=2*cos(t);v3:=1; 
uniform vec3 lightColor v1:=1;v2:=1;v3:=1;
uniform vec3 viewPos v1:=cam_posX;v2:=cam_posY;v3:=cam_posZ; 
```
As you can see, we are using the following format in order to specify that the variable needs to be sent to the shader:

`uniform <variable_type> <variable_name> v1:=<value1>;vN:=<valueN>;`

For example, if we want to send one float, we should write:

`uniform float ambientStrength v1:=0.1;` --> In this example we are sending the value 0.1 to the `float` variable named `ambientStrength`

And if we want to send a vector of 3 floats (vec3), we can use:

`uniform vec3 lightPos v1:=3*sin(t);v2:=2*cos(t);v3:=1;` --> In this example we are sending the light position in a 'vec3' variable named `lightPos`. Please note that we can use some special variables (like `t` for the time), which are specified [here](https://github.com/Spontz/Phoenix/wiki#variables). Depending on the section, some other variables will be sent, in our case (`drawScene`), the list of additional variables sent by this section are specified [here](https://github.com/Spontz/Phoenix/wiki/Sections-description#drawscene).

Additional notes:
* What about the `uniform sampler2D texture_diffuse1` variable? why is not being sent by the section?? Well, that is a variable that is automatically sent by the `drawScene` section (which are specified [here](https://github.com/Spontz/Phoenix/wiki/Sections-description#drawscene)), but if you want to send your own texture to the model, you could do it by specifying your own texture in the section, like this:

`uniform sampler2D texture_diffuse1 0 /pool/textures/my_texture.jpg`

Or using an fbo! like this:
`uniform sampler2D texture_diffuse1 0 fbo2`

If you want to know more about the format for sending textures to the shaders, please check the [following link](https://github.com/Spontz/Phoenix/wiki#using-texture-variables-sampler2d).