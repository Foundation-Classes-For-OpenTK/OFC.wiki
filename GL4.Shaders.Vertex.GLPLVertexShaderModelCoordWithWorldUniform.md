##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelCoordWithWorldUniform Class
Shader, Model co-ords with uniform 22 being set up by render list with world offset  
colour is given by an array of basecolours, and the world position.W selectes the base colour  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : World position offset, W selects base colour, -1 turns off   
Out:  
     gl_Position  
     location 1 modelpos  
     location 2 instance id  
     location 3 basecolor for fragment shader  
     location 4 drawid (4.6) for multidraws  
```csharp
public class GLPLVertexShaderModelCoordWithWorldUniform : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelCoordWithWorldUniform  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldUniform_GLPLVertexShaderModelCoordWithWorldUniform(System_Drawing_Color__)'></a>
***
### GLPLVertexShaderModelCoordWithWorldUniform.GLPLVertexShaderModelCoordWithWorldUniform(Color[]) Constructor
Constructor  
```csharp
public GLPLVertexShaderModelCoordWithWorldUniform(System.Drawing.Color[] basecolours=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldUniform_GLPLVertexShaderModelCoordWithWorldUniform(System_Drawing_Color__)_basecolours'></a>
`basecolours` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional, set of basecolours for fragment shader, worldpos.W picks colour
  
  
