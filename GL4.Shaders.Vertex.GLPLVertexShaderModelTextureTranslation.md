##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelTextureTranslation Class
Shader, Translation, Texture, Modelpos, transform  
```csharp
public class GLPLVertexShaderModelTextureTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelTextureTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTextureTranslation_GLPLVertexShaderModelTextureTranslation(bool)'></a>
***
### GLPLVertexShaderModelTextureTranslation.GLPLVertexShaderModelTextureTranslation(bool) Constructor
Constructor  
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
public GLPLVertexShaderModelTextureTranslation(bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTextureTranslation_GLPLVertexShaderModelTextureTranslation(bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Is shader to be saveable
  
  
