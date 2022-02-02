##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderWorldTexture Class
Shader, Texture, Modelpos, transform  
```csharp
public class GLPLVertexShaderWorldTexture : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderWorldTexture  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTexture_GLPLVertexShaderWorldTexture()'></a>
***
### GLPLVertexShaderWorldTexture.GLPLVertexShaderWorldTexture() Constructor
Constructor   
           Requires:  
                location 0 : position: vec4 vertex array of positions  
                location 1 : vec2 texture co-ords  
                uniform buffer 0 :  : GL MatrixCalc  
           Out:  
                gl_Position  
                location 0 : vs_textureCoordinate  
                location 1 : modelpos  
           
```csharp
public GLPLVertexShaderWorldTexture();
```
  
