##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureModelCoordWithObjectTranslation Class
Shader, Translation, Texture, Modelpos, transform  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords, w is ignored  
     location 1 : vec2 texture co-ords  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 array of transforms  
Out:  
     gl_Position  
     location 0: vs_textureCoordinate  
     location 1: modelpos  
```csharp
public class GLPLVertexShaderTextureModelCoordWithObjectTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureModelCoordWithObjectTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithObjectTranslation_GLPLVertexShaderTextureModelCoordWithObjectTranslation(bool)'></a>
***
### GLPLVertexShaderTextureModelCoordWithObjectTranslation.GLPLVertexShaderTextureModelCoordWithObjectTranslation(bool) Constructor
Constructor  
```csharp
public GLPLVertexShaderTextureModelCoordWithObjectTranslation(bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithObjectTranslation_GLPLVertexShaderTextureModelCoordWithObjectTranslation(bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Is shader to be saveable
  
  
