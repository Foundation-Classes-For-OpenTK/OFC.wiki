##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Geo](GLOFC-Class-List#GLOFC_GL4_Shaders_Geo 'GLOFC.GL4.Shaders.Geo')
***
### GLPLGeoShaderFindTriangles Class
Geo shader, find triangle under cursor. Combine with your chosen vertex shader feeding in ProjectionModelMatrix values  
using a RenderableItem. Call SetScreenCoords before render executes   
```csharp
public class GLPLGeoShaderFindTriangles : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLGeoShaderFindTriangles  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_GLPLGeoShaderFindTriangles(GLOFC_GL4_GLStorageBlock_int_bool)'></a>
***
### GLPLGeoShaderFindTriangles.GLPLGeoShaderFindTriangles(GLStorageBlock, int, bool) Constructor
Constructor  
Requires:  
    gl_in positions triangles  
    2 : instance[] instance number.   
    4 : drawid[] instance number.   
output:  
    To buffer bound structure Positions  
Optional call SetGroup to pass in a group number for the results to pass it back out  
Call GetResult after Executing the shader/RI combo.   
```csharp
public GLPLGeoShaderFindTriangles(GLOFC.GL4.GLStorageBlock buffer, int maximumresultsp, bool forwardfacing=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_GLPLGeoShaderFindTriangles(GLOFC_GL4_GLStorageBlock_int_bool)_buffer'></a>
`buffer` [GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
Storage Buffer to place results in
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_GLPLGeoShaderFindTriangles(GLOFC_GL4_GLStorageBlock_int_bool)_maximumresultsp'></a>
`maximumresultsp` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum number of results
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_GLPLGeoShaderFindTriangles(GLOFC_GL4_GLStorageBlock_int_bool)_forwardfacing'></a>
`forwardfacing` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Triangles are forward facing
  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_GetResult()'></a>
***
### GLPLGeoShaderFindTriangles.GetResult() Method
Get results  
```csharp
public OpenTK.Vector4[] GetResult();
```
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
null or vec4 array. Each vec4: PrimitiveID, InstanceID, average Z of triangle points, draw ID | group
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetGroup(int)'></a>
***
### GLPLGeoShaderFindTriangles.SetGroup(int) Method
Setting this value OR in this group ID with the index to return extra info   
```csharp
public void SetGroup(int g);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetGroup(int)_g'></a>
`g` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetScreenCoords(System_Drawing_Point_System_Drawing_Size_int)'></a>
***
### GLPLGeoShaderFindTriangles.SetScreenCoords(Point, Size, int) Method
Set up screen coords ready for renderitem execute  
```csharp
public void SetScreenCoords(System.Drawing.Point cursorpos, System.Drawing.Size windowsize, int margin=10);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetScreenCoords(System_Drawing_Point_System_Drawing_Size_int)_cursorpos'></a>
`cursorpos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Cursor position in viewport
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetScreenCoords(System_Drawing_Point_System_Drawing_Size_int)_windowsize'></a>
`windowsize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Size of window
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_SetScreenCoords(System_Drawing_Point_System_Drawing_Size_int)_margin'></a>
`margin` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Size of find margin, the wider, the less accurate the position needs to be
  
  
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLGeoShaderFindTriangles.Start(GLMatrixCalc) Method
Start shader, called by execute 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
