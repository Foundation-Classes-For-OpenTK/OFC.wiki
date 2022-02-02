##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelCoordWithObjectTranslation Class
Shader, Translation, Modelpos, transform  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords, W is ignored  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 array of transforms  
Out:  
     gl_Position  
     location 1: modelpos  
```csharp
public class GLPLVertexShaderModelCoordWithObjectTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelCoordWithObjectTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithObjectTranslation_GLPLVertexShaderModelCoordWithObjectTranslation()'></a>
***
### GLPLVertexShaderModelCoordWithObjectTranslation.GLPLVertexShaderModelCoordWithObjectTranslation() Constructor
Constructor 
```csharp
public GLPLVertexShaderModelCoordWithObjectTranslation();
```
  
