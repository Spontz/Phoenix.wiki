# DrawScene
Draws a scene :)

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