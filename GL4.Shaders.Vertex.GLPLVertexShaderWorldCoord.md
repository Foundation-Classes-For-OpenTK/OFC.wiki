##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderWorldCoord Class
Shader, No extra translation, direct move, but with posibility of using external Y  
```csharp
public class GLPLVertexShaderWorldCoord : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderWorldCoord  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord_GLPLVertexShaderWorldCoord(bool)'></a>
***
### GLPLVertexShaderWorldCoord.GLPLVertexShaderWorldCoord(bool) Constructor
Constructor   
           Requires:  
                location 0 : vec4 positions (W ignored)  
                uniform buffer 0 : standard Matrix uniform block GLMatrixCalcUniformBlock  
                uniform 22 : float Y optional  
           
```csharp
public GLPLVertexShaderWorldCoord(bool yfromuniform=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord_GLPLVertexShaderWorldCoord(bool)_yfromuniform'></a>
`yfromuniform` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to take Y from uniform 22
  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord_SetY(float)'></a>
***
### GLPLVertexShaderWorldCoord.SetY(float) Method
Set Y 
```csharp
public void SetY(float y);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord_SetY(float)_y'></a>
`y` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
