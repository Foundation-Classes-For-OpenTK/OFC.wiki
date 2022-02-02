##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderFixedColorPalletWorldCoords Class
Shader Colours  
Requires:  
     location 0 : position: vec4 vertex array of world positions, w = colour image index,  fixed Y if required  
     uniform buffer 0 : GL MatrixCalc with ScreenMatrix set up  
Out:  
     location 0: vs_color  
     gl_Position  
```csharp
public class GLPLVertexShaderFixedColorPalletWorldCoords : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderFixedColorPalletWorldCoords  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(OpenTK_Vector4___bool)'></a>
***
### GLPLVertexShaderFixedColorPalletWorldCoords.GLPLVertexShaderFixedColorPalletWorldCoords(Vector4[], bool) Constructor
Contructor  
```csharp
public GLPLVertexShaderFixedColorPalletWorldCoords(OpenTK.Vector4[] colourarray, bool yfromuniform=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(OpenTK_Vector4___bool)_colourarray'></a>
`colourarray` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of colours as vec4
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(OpenTK_Vector4___bool)_yfromuniform'></a>
`yfromuniform` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to take Y from uniform 22
  
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(System_Drawing_Color___bool)'></a>
***
### GLPLVertexShaderFixedColorPalletWorldCoords.GLPLVertexShaderFixedColorPalletWorldCoords(Color[], bool) Constructor
Contructor  
```csharp
public GLPLVertexShaderFixedColorPalletWorldCoords(System.Drawing.Color[] colourarray, bool yfromuniform);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(System_Drawing_Color___bool)_colourarray'></a>
`colourarray` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of colours
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_GLPLVertexShaderFixedColorPalletWorldCoords(System_Drawing_Color___bool)_yfromuniform'></a>
`yfromuniform` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to take Y from uniform 22
  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_SetY(float)'></a>
***
### GLPLVertexShaderFixedColorPalletWorldCoords.SetY(float) Method
Set Y 
```csharp
public void SetY(float y);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderFixedColorPalletWorldCoords_SetY(float)_y'></a>
`y` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
