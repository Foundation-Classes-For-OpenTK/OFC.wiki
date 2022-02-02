##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderColorWorldCoord Class
Shader with colour input  
```csharp
public class GLPLVertexShaderColorWorldCoord : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderColorWorldCoord  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord_GLPLVertexShaderColorWorldCoord(bool)'></a>
***
### GLPLVertexShaderColorWorldCoord.GLPLVertexShaderColorWorldCoord(bool) Constructor
Constructor   
           Requires:  
                location 0 : vec4 positions in world space (W ignored)  
                location 1 : vec4 color components  
                uniform buffer 0 : standard Matrix uniform block GLMatrixCalcUniformBlock  
                uniform 22 : optional offset  
           Out:  
                location 0: vs_color  
                gl_Position  
           
```csharp
public GLPLVertexShaderColorWorldCoord(bool useoffset=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord_GLPLVertexShaderColorWorldCoord(bool)_useoffset'></a>
`useoffset` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use vector 4 offset from uniform 22 and add
  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord_SetOffset(OpenTK_Vector4)'></a>
***
### GLPLVertexShaderColorWorldCoord.SetOffset(Vector4) Method
Set Offset 
```csharp
public void SetOffset(OpenTK.Vector4 y);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord_SetOffset(OpenTK_Vector4)_y'></a>
`y` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
  
