##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelMatrixColor Class
Shader, Matrix Translation, instanced ID colour  
```csharp
public class GLPLVertexShaderModelMatrixColor : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelMatrixColor  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrixColor_GLPLVertexShaderModelMatrixColor()'></a>
***
### GLPLVertexShaderModelMatrixColor.GLPLVertexShaderModelMatrixColor() Constructor
Constructor   
           Requires:  
                location 0 : position: vec4 vertex array of positions of model  
                location 4 : transform: mat4 array of transforms..   
                uniform buffer 0 : GL MatrixCalc  
           Out:  
                gl_Position  
                location 0 : vs_color is based on instance ID (this is used mostly for debugging)  
                location 1 : modelpos  
           
```csharp
public GLPLVertexShaderModelMatrixColor();
```
  
