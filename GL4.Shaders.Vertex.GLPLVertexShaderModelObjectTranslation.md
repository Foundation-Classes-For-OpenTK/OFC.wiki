##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelObjectTranslation Class
Shader, Translation, Modelpos, transform  
```csharp
public class GLPLVertexShaderModelObjectTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelObjectTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelObjectTranslation_GLPLVertexShaderModelObjectTranslation()'></a>
***
### GLPLVertexShaderModelObjectTranslation.GLPLVertexShaderModelObjectTranslation() Constructor
Constructor   
           Requires:  
                location 0 : position: vec4 vertex array of positions model coords, W is ignored  
                uniform buffer 0 : GL MatrixCalc  
                uniform 22 : objecttransform: mat4 array of transforms  
           Out:  
                gl_Position  
                location 1: modelpos  
           
```csharp
public GLPLVertexShaderModelObjectTranslation();
```
  
