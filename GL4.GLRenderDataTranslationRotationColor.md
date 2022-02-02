##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataTranslationRotationColor Class
Rotation, Position, Scale plus Color data in ColorBind. Expands on GLRenderDataTranslationRotation  
```csharp
public class GLRenderDataTranslationRotationColor : GLOFC.GL4.GLRenderDataTranslationRotation
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLRenderDataTranslationRotation](GLOFC_GL4_GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation') &#129106; GLRenderDataTranslationRotationColor  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)'></a>
***
### GLRenderDataTranslationRotationColor.GLRenderDataTranslationRotationColor(Color, Vector3, float, float, float, float, int) Constructor
Constructor
```csharp
public GLRenderDataTranslationRotationColor(System.Drawing.Color c, OpenTK.Vector3 p, float rx=0f, float ry=0f, float rz=0f, float scale=1f, int uniformbinding=25);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_rx'></a>
`rx` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_ry'></a>
`ry` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_rz'></a>
`rz` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_float_float_float_float_int)_uniformbinding'></a>
`uniformbinding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)'></a>
***
### GLRenderDataTranslationRotationColor.GLRenderDataTranslationRotationColor(Color, Vector3, Vector3, float, int) Constructor
Constructor
```csharp
public GLRenderDataTranslationRotationColor(System.Drawing.Color c, OpenTK.Vector3 p, OpenTK.Vector3 rotp, float scale=1f, int uniformbinding=25);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)_rotp'></a>
`rotp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_GLRenderDataTranslationRotationColor(System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_float_int)_uniformbinding'></a>
`uniformbinding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_ColorBind'></a>
***
### GLRenderDataTranslationRotationColor.ColorBind Property
Color bind
```csharp
public int ColorBind { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataTranslationRotationColor.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind color and other data to uniforms 
```csharp
public override void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
