##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderState Class
Wraps the openGL main state variables in a class so they get selected correctly for each render.  
             An instance of this class is associated with each GLRenderableItem  
            
```csharp
public class GLRenderState
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderState  
***
# Constructors
<a name='GLOFC_GL4_GLRenderState_GLRenderState()'></a>
***
### GLRenderState.GLRenderState() Constructor
Create a default render state 
```csharp
public GLRenderState();
```
  
<a name='GLOFC_GL4_GLRenderState_GLRenderState(GLOFC_GL4_GLRenderState)'></a>
***
### GLRenderState.GLRenderState(GLRenderState) Constructor
Copy constructor 
```csharp
public GLRenderState(GLOFC.GL4.GLRenderState prev);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_GLRenderState(GLOFC_GL4_GLRenderState)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
  
***
# Fields
<a name='GLOFC_GL4_GLRenderState_ColorMasking'></a>
***
### GLRenderState.ColorMasking Field
Set Colour Masking. Default is All. 
```csharp
public ColorMask ColorMasking;
```
##### Field Value
[ColorMask](GL4.GLRenderState#GLOFC.GL4.GLRenderState.ColorMask 'GLOFC.GL4.GLRenderState.ColorMask')
  
***
# Properties
<a name='GLOFC_GL4_GLRenderState_BlendDestA'></a>
***
### GLRenderState.BlendDestA Property
Blend Dest A. Default is OneMinusSrcAlpha 
```csharp
public OpenTK.Graphics.OpenGL4.BlendingFactorDest BlendDestA { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendingFactorDest](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendFunc.xhtml 'OpenTK.Graphics.OpenGL4.BlendingFactorDest')
  
<a name='GLOFC_GL4_GLRenderState_BlendDestRGB'></a>
***
### GLRenderState.BlendDestRGB Property
Blend Dest RGB. Default is OneMinusSrcAlpha 
```csharp
public OpenTK.Graphics.OpenGL4.BlendingFactorDest BlendDestRGB { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendingFactorDest](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendFunc.xhtml 'OpenTK.Graphics.OpenGL4.BlendingFactorDest')
  
<a name='GLOFC_GL4_GLRenderState_BlendEnable'></a>
***
### GLRenderState.BlendEnable Property
Blend Enable on/off. Default is on
```csharp
public bool BlendEnable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLRenderState_BlendEquationA'></a>
***
### GLRenderState.BlendEquationA Property
Blend Equation A. Default is FuncAdd 
```csharp
public OpenTK.Graphics.OpenGL4.BlendEquationMode BlendEquationA { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendEquationMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendEquation.xhtml 'OpenTK.Graphics.OpenGL4.BlendEquationMode')
  
<a name='GLOFC_GL4_GLRenderState_BlendEquationRGB'></a>
***
### GLRenderState.BlendEquationRGB Property
Blend Equation RGB. Default is FuncAdd 
```csharp
public OpenTK.Graphics.OpenGL4.BlendEquationMode BlendEquationRGB { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendEquationMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendEquation.xhtml 'OpenTK.Graphics.OpenGL4.BlendEquationMode')
  
<a name='GLOFC_GL4_GLRenderState_BlendSourceA'></a>
***
### GLRenderState.BlendSourceA Property
Blend Source A. Default is SrcAlpha 
```csharp
public OpenTK.Graphics.OpenGL4.BlendingFactorSrc BlendSourceA { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendingFactorSrc](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendFunc.xhtml 'OpenTK.Graphics.OpenGL4.BlendingFactorSrc')
  
<a name='GLOFC_GL4_GLRenderState_BlendSourceRGB'></a>
***
### GLRenderState.BlendSourceRGB Property
Blend Source RGB. Default is SrcAlpha 
```csharp
public OpenTK.Graphics.OpenGL4.BlendingFactorSrc BlendSourceRGB { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.BlendingFactorSrc](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlendFunc.xhtml 'OpenTK.Graphics.OpenGL4.BlendingFactorSrc')
  
<a name='GLOFC_GL4_GLRenderState_ClipDistanceEnable'></a>
***
### GLRenderState.ClipDistanceEnable Property
Number of clip distances to consider. 0 off. Default 0 
```csharp
public int ClipDistanceEnable { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderState_CullFace'></a>
***
### GLRenderState.CullFace Property
Cull Face on/off
```csharp
public System.Nullable<bool> CullFace { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_DepthClamp'></a>
***
### GLRenderState.DepthClamp Property
Depth Clamp on/off. Default is off 
```csharp
public bool DepthClamp { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLRenderState_DepthFunctionMode'></a>
***
### GLRenderState.DepthFunctionMode Property
Depth function mode. Default is Less. 
```csharp
public OpenTK.Graphics.OpenGL4.DepthFunction DepthFunctionMode { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.DepthFunction](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glDepthFunc.xhtml 'OpenTK.Graphics.OpenGL4.DepthFunction')
  
<a name='GLOFC_GL4_GLRenderState_DepthTest'></a>
***
### GLRenderState.DepthTest Property
Depth Test on/off
```csharp
public bool DepthTest { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLRenderState_Discard'></a>
***
### GLRenderState.Discard Property
Discard all render on/off. Default is off
```csharp
public bool Discard { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLRenderState_FrontFace'></a>
***
### GLRenderState.FrontFace Property
Front face direction. Cw or Ccw
```csharp
public System.Nullable<OpenTK.Graphics.OpenGL4.FrontFaceDirection> FrontFace { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_LineSmooth'></a>
***
### GLRenderState.LineSmooth Property
Line Smooth on/off
```csharp
public System.Nullable<bool> LineSmooth { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_LineWidth'></a>
***
### GLRenderState.LineWidth Property
Line Width
```csharp
public System.Nullable<float> LineWidth { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PatchSize'></a>
***
### GLRenderState.PatchSize Property
Patch size, number of
```csharp
public System.Nullable<int> PatchSize { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PointSize'></a>
***
### GLRenderState.PointSize Property
Point size 
```csharp
public System.Nullable<float> PointSize { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PointSmooth'></a>
***
### GLRenderState.PointSmooth Property
Point smooth on/off
```csharp
public System.Nullable<bool> PointSmooth { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PointSprite'></a>
***
### GLRenderState.PointSprite Property
Point sprite on/off 
```csharp
public System.Nullable<bool> PointSprite { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PolygonModeFrontAndBack'></a>
***
### GLRenderState.PolygonModeFrontAndBack Property
Poly Mode - Point, Line or Fill
```csharp
public System.Nullable<OpenTK.Graphics.OpenGL4.PolygonMode> PolygonModeFrontAndBack { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PolygonSmooth'></a>
***
### GLRenderState.PolygonSmooth Property
Polygon Smooth on/off
```csharp
public System.Nullable<bool> PolygonSmooth { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_PrimitiveRestart'></a>
***
### GLRenderState.PrimitiveRestart Property
Primitive restart value. Null is disabled 
```csharp
public System.Nullable<uint> PrimitiveRestart { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_GLRenderState_WriteDepthBuffer'></a>
***
### GLRenderState.WriteDepthBuffer Property
Write Depth buffer on/off. Default is on.
```csharp
public bool WriteDepthBuffer { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderState_ApplyState(GLOFC_GL4_GLRenderState)'></a>
***
### GLRenderState.ApplyState(GLRenderState) Method
This sets the GL state variables to the render state this object requires. Called by RenderableItem
```csharp
public void ApplyState(GLOFC.GL4.GLRenderState newstate);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_ApplyState(GLOFC_GL4_GLRenderState)_newstate'></a>
`newstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
  
<a name='GLOFC_GL4_GLRenderState_Lines(float_bool)'></a>
***
### GLRenderState.Lines(float, bool) Method
Render setup for primitive Lines, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Lines(float linewidth=1f, bool smooth=true);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Lines(float_bool)_linewidth'></a>
`linewidth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderState_Lines(float_bool)_smooth'></a>
`smooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Lines(GLOFC_GL4_GLRenderState_float_bool)'></a>
***
### GLRenderState.Lines(GLRenderState, float, bool) Method
Render setup for primitive Lines from a previous RS, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Lines(GLOFC.GL4.GLRenderState prev, float linewidth=1f, bool smooth=true);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Lines(GLOFC_GL4_GLRenderState_float_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Lines(GLOFC_GL4_GLRenderState_float_bool)_linewidth'></a>
`linewidth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderState_Lines(GLOFC_GL4_GLRenderState_float_bool)_smooth'></a>
`smooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)'></a>
***
### GLRenderState.Patches(GLRenderState, int, FrontFaceDirection, bool, PolygonMode) Method
Render setup for primitive Patches from a previous RS, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Patches(GLOFC.GL4.GLRenderState prev, int patchsize=4, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_patchsize'></a>
`patchsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(GLOFC_GL4_GLRenderState_int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)'></a>
***
### GLRenderState.Patches(int, FrontFaceDirection, bool, PolygonMode) Method
Render setup for primitive Patches, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Patches(int patchsize=4, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Patches(int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_patchsize'></a>
`patchsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Patches(int_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Points(float_bool)'></a>
***
### GLRenderState.Points(float, bool) Method
Render setup for primitive Points, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Points(float pointsize=1f, bool smooth=true);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Points(float_bool)_pointsize'></a>
`pointsize` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderState_Points(float_bool)_smooth'></a>
`smooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Points(GLOFC_GL4_GLRenderState_float_bool)'></a>
***
### GLRenderState.Points(GLRenderState, float, bool) Method
Render setup for primitive Points from a previous RS, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Points(GLOFC.GL4.GLRenderState prev, float pointsize=1f, bool smooth=true);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Points(GLOFC_GL4_GLRenderState_float_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Points(GLOFC_GL4_GLRenderState_float_bool)_pointsize'></a>
`pointsize` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderState_Points(GLOFC_GL4_GLRenderState_float_bool)_smooth'></a>
`smooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_PointsByProgram()'></a>
***
### GLRenderState.PointsByProgram() Method
Render setup for primitive Points by Program, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState PointsByProgram();
```
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_PointSprites()'></a>
***
### GLRenderState.PointSprites() Method
Render setup for primitive Point sprites, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState PointSprites();
```
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_PointSprites(GLOFC_GL4_GLRenderState)'></a>
***
### GLRenderState.PointSprites(GLRenderState) Method
Render setup for primitive Point sprites from a previous RS, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState PointSprites(GLOFC.GL4.GLRenderState prev);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_PointSprites(GLOFC_GL4_GLRenderState)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Quads(GLRenderState, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Quads from a previous RS, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Quads(GLOFC.GL4.GLRenderState prev, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Quads(FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Quads, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Quads(OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Quads(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Quads(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Start()'></a>
***
### GLRenderState.Start() Method
Called by WinFormControl, this sets up the initial render state 
```csharp
public static GLOFC.GL4.GLRenderState Start();
```
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(GLRenderState, DrawElementsType, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Trianges from a previous RS with primitive restart, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(GLOFC.GL4.GLRenderState prev, OpenTK.Graphics.OpenGL4.DrawElementsType primitiverestarttype, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_primitiverestarttype'></a>
`primitiverestarttype` [OpenTK.Graphics.OpenGL4.DrawElementsType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElementsIndirect.xhtml 'OpenTK.Graphics.OpenGL4.DrawElementsType')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(GLRenderState, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Triangles, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(GLOFC.GL4.GLRenderState prev, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(GLRenderState, uint, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Triangles from a previous RS and with primitive restart, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(GLOFC.GL4.GLRenderState prev, uint primitiverestart, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_prev'></a>
`prev` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_primitiverestart'></a>
`primitiverestart` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(GLOFC_GL4_GLRenderState_uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(DrawElementsType, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Triangles with primitive restart, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(OpenTK.Graphics.OpenGL4.DrawElementsType primitiverestarttype, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_primitiverestarttype'></a>
`primitiverestarttype` [OpenTK.Graphics.OpenGL4.DrawElementsType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElementsIndirect.xhtml 'OpenTK.Graphics.OpenGL4.DrawElementsType')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_DrawElementsType_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Triangles, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)'></a>
***
### GLRenderState.Tri(uint, FrontFaceDirection, bool, PolygonMode, bool) Method
Render setup for primitive Triangles with primitive restart, with optional control over various parameters of the primitive 
```csharp
public static GLOFC.GL4.GLRenderState Tri(uint primitiverestart, OpenTK.Graphics.OpenGL4.FrontFaceDirection frontface=OpenTK.Graphics.OpenGL4.FrontFaceDirection.Ccw, bool cullface=true, OpenTK.Graphics.OpenGL4.PolygonMode polygonmode=OpenTK.Graphics.OpenGL4.PolygonMode.Fill, bool polysmooth=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_primitiverestart'></a>
`primitiverestart` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_frontface'></a>
`frontface` [OpenTK.Graphics.OpenGL4.FrontFaceDirection](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFrontFace.xhtml 'OpenTK.Graphics.OpenGL4.FrontFaceDirection')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polygonmode'></a>
`polygonmode` [OpenTK.Graphics.OpenGL4.PolygonMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glPolygonMode.xhtml 'OpenTK.Graphics.OpenGL4.PolygonMode')  
  
<a name='GLOFC_GL4_GLRenderState_Tri(uint_OpenTK_Graphics_OpenGL4_FrontFaceDirection_bool_OpenTK_Graphics_OpenGL4_PolygonMode_bool)_polysmooth'></a>
`polysmooth` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
***
# Enums
<a name='GLOFC_GL4_GLRenderState_ColorMask'></a>
***
### GLRenderState.ColorMask Enum
Colour Mask flags 
```csharp
public enum GLRenderState.ColorMask

```
##### Fields
<a name='GLOFC_GL4_GLRenderState_ColorMask_All'></a>
`All` 15  
All 
  
<a name='GLOFC_GL4_GLRenderState_ColorMask_Alpha'></a>
`Alpha` 8  
Alpha mask 
  
<a name='GLOFC_GL4_GLRenderState_ColorMask_Blue'></a>
`Blue` 4  
Blue mask 
  
<a name='GLOFC_GL4_GLRenderState_ColorMask_Green'></a>
`Green` 2  
Green mask 
  
<a name='GLOFC_GL4_GLRenderState_ColorMask_Red'></a>
`Red` 1  
Red mask 
  
  
