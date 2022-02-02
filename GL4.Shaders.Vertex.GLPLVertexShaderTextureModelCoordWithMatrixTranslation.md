##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureModelCoordWithMatrixTranslation Class
Shader, Translation, Texture, autoscale and with matrix controlling rotation, position  
image scaling with min/max per object  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords  
     location 1 : vec2 texture co-ordinates  
     location 4 : transform: mat4 array of transforms.  position and rotation only, unit size, with:  
                  [0][3] = image min size (autoscale>0)  
                  [1][3] = image max size (autoscale>0)  
                  [2][3] = image scaling (autoscale>0)  
                  [3][3] = image no  
     uniform buffer 0 : GL MatrixCalc  
Out:  
     location 0 : vs_textureCoordinate  
     location 1 : modelpos  
     location 2 : instance count  
     location 4 : transform[3][3] image no value as int  
     gl_Position  
```csharp
public class GLPLVertexShaderTextureModelCoordWithMatrixTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureModelCoordWithMatrixTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithMatrixTranslation_GLPLVertexShaderTextureModelCoordWithMatrixTranslation(float_bool)'></a>
***
### GLPLVertexShaderTextureModelCoordWithMatrixTranslation.GLPLVertexShaderTextureModelCoordWithMatrixTranslation(float, bool) Constructor
Constructor  
```csharp
public GLPLVertexShaderTextureModelCoordWithMatrixTranslation(float autoscale=0f, bool useeyedistance=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithMatrixTranslation_GLPLVertexShaderTextureModelCoordWithMatrixTranslation(float_bool)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithMatrixTranslation_GLPLVertexShaderTextureModelCoordWithMatrixTranslation(float_bool)_useeyedistance'></a>
`useeyedistance` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use eye distance to lookat to autoscale, else use distance between object and eye
  
  
