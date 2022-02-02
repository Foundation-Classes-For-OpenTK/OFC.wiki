##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLMatrixCalc Class
This class holds and computes the model and projection matrices, and the screen co-ord matrix  
```csharp
public class GLMatrixCalc
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMatrixCalc  
***
# Constructors
<a name='GLOFC_GLMatrixCalc_GLMatrixCalc()'></a>
***
### GLMatrixCalc.GLMatrixCalc() Constructor
Construct 
```csharp
public GLMatrixCalc();
```
  
***
# Properties
<a name='GLOFC_GLMatrixCalc_CountMatrixCalcs'></a>
***
### GLMatrixCalc.CountMatrixCalcs Property
Incremented when Model or Project matrix changed
```csharp
public int CountMatrixCalcs { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GLMatrixCalc_DepthRange'></a>
***
### GLMatrixCalc.DepthRange Property
Depth range (near,far) of Z to apply to viewport transformation to screen coords from normalised device coords (0..1)
```csharp
public OpenTK.Vector2 DepthRange { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
<a name='GLOFC_GLMatrixCalc_EyeDistance'></a>
***
### GLMatrixCalc.EyeDistance Property
Eye Distance (after CalculateModelMatrix)
```csharp
public float EyeDistance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_EyePosition'></a>
***
### GLMatrixCalc.EyePosition Property
Eye Position (after CalculateModelMatrix)
```csharp
public OpenTK.Vector3 EyePosition { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_GLMatrixCalc_Fov'></a>
***
### GLMatrixCalc.Fov Property
Field of view, radians, in perspective mode
```csharp
public float Fov { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_FovDeg'></a>
***
### GLMatrixCalc.FovDeg Property
Fov in degrees 
```csharp
public float FovDeg { get; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_FovFactor'></a>
***
### GLMatrixCalc.FovFactor Property
Fov Scaling factor 
```csharp
public float FovFactor { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_GetResMat'></a>
***
### GLMatrixCalc.GetResMat Property
Res Mat. Used for calculating positions on the screen from pixel positions.  Remembering Apollo 
```csharp
public OpenTK.Matrix4 GetResMat { get; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GLMatrixCalc_InPerspectiveMode'></a>
***
### GLMatrixCalc.InPerspectiveMode Property
Perspective mode 
```csharp
public bool InPerspectiveMode { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMatrixCalc_LookAt'></a>
***
### GLMatrixCalc.LookAt Property
Look At Position (after CalculateModelMatrix)
```csharp
public OpenTK.Vector3 LookAt { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_GLMatrixCalc_ModelAxisPositiveZAwayFromViewer'></a>
***
### GLMatrixCalc.ModelAxisPositiveZAwayFromViewer Property
OpenGL operates a +X to right, +Y upwards, and +Z towards the viewer.  
You may want to operate a +X to right, +Y upwards, and +Z away from viewer.  The majority of OFC is in this mode.  
Setting this to true enables this.   
Note the winding of surfaces will be affected. The winding of surfaces will need changing or changing the FrontFace mode will be required.   
This should be set at startup. Changing it requires new Model and Project matrix calculations  
```csharp
public bool ModelAxisPositiveZAwayFromViewer { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMatrixCalc_ModelMatrix'></a>
***
### GLMatrixCalc.ModelMatrix Property
Model Matrix (after CalculateModelMatrix)
```csharp
public OpenTK.Matrix4 ModelMatrix { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GLMatrixCalc_OrthographicDistance'></a>
***
### GLMatrixCalc.OrthographicDistance Property
Orthographic, give scale
```csharp
public float OrthographicDistance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_PerspectiveFarZDistance'></a>
***
### GLMatrixCalc.PerspectiveFarZDistance Property
Model maximum z (corresponding to GL viewport Z=1)
```csharp
public float PerspectiveFarZDistance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_PerspectiveNearZDistance'></a>
***
### GLMatrixCalc.PerspectiveNearZDistance Property
Model minimum z (corresponding to GL viewport Z=0)   
           Don't set this too small othersize depth testing starts going wrong as you exceed the depth buffer resolution  
           
```csharp
public float PerspectiveNearZDistance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GLMatrixCalc_ProjectionMatrix'></a>
***
### GLMatrixCalc.ProjectionMatrix Property
Projection Position (after CalculateProjectionMatrix)
```csharp
public OpenTK.Matrix4 ProjectionMatrix { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GLMatrixCalc_ProjectionModelMatrix'></a>
***
### GLMatrixCalc.ProjectionModelMatrix Property
ModelProjection Position (after CalculateModelMatrix)
```csharp
public OpenTK.Matrix4 ProjectionModelMatrix { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GLMatrixCalc_ScreenCoordClipSpaceOffset'></a>
***
### GLMatrixCalc.ScreenCoordClipSpaceOffset Property
Origin in clip space (-1,1) = top left, screen coord (0,0)
```csharp
public virtual System.Drawing.PointF ScreenCoordClipSpaceOffset { get; set; }
```
##### Property Value
[System.Drawing.PointF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.PointF 'System.Drawing.PointF')
  
<a name='GLOFC_GLMatrixCalc_ScreenCoordClipSpaceSize'></a>
***
### GLMatrixCalc.ScreenCoordClipSpaceSize Property
Clip space size to use for screen coords, override to set up another
```csharp
public virtual System.Drawing.SizeF ScreenCoordClipSpaceSize { get; set; }
```
##### Property Value
[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')
  
<a name='GLOFC_GLMatrixCalc_ScreenCoordMax'></a>
***
### GLMatrixCalc.ScreenCoordMax Property
Screen co-ords max. Does not have to match the screensize. If not, you get a fixed scalable area
```csharp
public System.Drawing.Size ScreenCoordMax { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GLMatrixCalc_ScreenSize'></a>
***
### GLMatrixCalc.ScreenSize Property
Screen size, total, of GL window. 
```csharp
public System.Drawing.Size ScreenSize { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GLMatrixCalc_ViewPort'></a>
***
### GLMatrixCalc.ViewPort Property
Area of window GL is drawing to - note 0,0 is top left, not the GL method of bottom left 
```csharp
public System.Drawing.Rectangle ViewPort { get; set; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')
  
<a name='GLOFC_GLMatrixCalc_ZNear'></a>
***
### GLMatrixCalc.ZNear Property
Projection Z Near (after CalculateProjectionMatrix) 
```csharp
public float ZNear { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GLMatrixCalc_AdjustViewSpaceToScreenCoord(System_Drawing_PointF)'></a>
***
### GLMatrixCalc.AdjustViewSpaceToScreenCoord(PointF) Method
Adjust view space co-ordinate to screen co-ordinate  
```csharp
public virtual System.Drawing.Point AdjustViewSpaceToScreenCoord(System.Drawing.PointF cs);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_AdjustViewSpaceToScreenCoord(System_Drawing_PointF)_cs'></a>
`cs` [System.Drawing.PointF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.PointF 'System.Drawing.PointF')  
  
##### Returns
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToScreenCoord(System_Drawing_Point)'></a>
***
### GLMatrixCalc.AdjustWindowCoordToScreenCoord(Point) Method
Adjust window coord point to screen co-ordinates  
           p is in window co-ords (gl_control), adjust to clip space taking into account view port and scaling  
           
```csharp
public virtual System.Drawing.Point AdjustWindowCoordToScreenCoord(System.Drawing.Point p);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToScreenCoord(System_Drawing_Point)_p'></a>
`p` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
##### Returns
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortClipSpace(System_Drawing_Point)'></a>
***
### GLMatrixCalc.AdjustWindowCoordToViewPortClipSpace(Point) Method
Adjust window coord point to view port coords  
           p is in window co-ords (gl_control), adjust to clip space taking into account view port and scaling  
           
```csharp
public virtual System.Drawing.PointF AdjustWindowCoordToViewPortClipSpace(System.Drawing.Point p);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortClipSpace(System_Drawing_Point)_p'></a>
`p` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
##### Returns
[System.Drawing.PointF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.PointF 'System.Drawing.PointF')  
  
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortCoord(int_int)'></a>
***
### GLMatrixCalc.AdjustWindowCoordToViewPortCoord(int, int) Method
Adjust x and y to view port co-ordinates  
           p is in windows coords (gl_Control), adjust to view port/clip space taking into account view port  
           
```csharp
public virtual System.Drawing.Point AdjustWindowCoordToViewPortCoord(int x, int y);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortCoord(int_int)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortCoord(int_int)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortCoord(System_Drawing_Point)'></a>
***
### GLMatrixCalc.AdjustWindowCoordToViewPortCoord(Point) Method
Adjust point to view port co-ordinates  
           p is in windows coords (gl_Control), adjust to view port/clip space  
           
```csharp
public virtual System.Drawing.Point AdjustWindowCoordToViewPortCoord(System.Drawing.Point p);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_AdjustWindowCoordToViewPortCoord(System_Drawing_Point)_p'></a>
`p` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
##### Returns
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector2_float_float)'></a>
***
### GLMatrixCalc.CalculateModelMatrix(Vector3, Vector2, float, float) Method
Calculate the model matrix, which is the model translated to world space then to view space, using a lookat, camera direction and distance  
```csharp
public void CalculateModelMatrix(OpenTK.Vector3 lookat, OpenTK.Vector2 cameradirection, float distance, float camerarotation);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector2_float_float)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
The lookat position 
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector2_float_float)_cameradirection'></a>
`cameradirection` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
The camera direction in degrees.  
            * camera.x rotates around the x axis (elevation) and camera.y rotates around the y axis (aziumth)  
            * Elevation: 0 is straignt up, 180 is straight down, 90 is level  
            * Azimuth in opengl +Z towards the viewer: 180 is straight forward, 0 is straight back  
            * Azimuth in +Z away from the viewer: 0 is straight forward, 180 is straight back  
            
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector2_float_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Distance between eye and lookat
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector2_float_float)_camerarotation'></a>
`camerarotation` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Camera rotation in degrees. 0 is upright
  
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### GLMatrixCalc.CalculateModelMatrix(Vector3, Vector3, float) Method
Calculate the model matrix, which is the model translated to world space then to view space, using a lookat, camera direction and distance  
```csharp
public void CalculateModelMatrix(OpenTK.Vector3 lookat, OpenTK.Vector3 eyeposition, float camerarotation);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector3_float)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
The lookat position 
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector3_float)_eyeposition'></a>
`eyeposition` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Where the eye is 
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3_OpenTK_Vector3_float)_camerarotation'></a>
`camerarotation` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Camera rotation in degrees. 0 is upright
  
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3d_OpenTK_Vector3d_double)'></a>
***
### GLMatrixCalc.CalculateModelMatrix(Vector3d, Vector3d, double) Method
Calculate the Projection matrix - projects the 3d model space to the 2D screen
```csharp
public void CalculateModelMatrix(OpenTK.Vector3d lookatd, OpenTK.Vector3d eyepositiond, double camerarotation);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3d_OpenTK_Vector3d_double)_lookatd'></a>
`lookatd` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3d_OpenTK_Vector3d_double)_eyepositiond'></a>
`eyepositiond` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLMatrixCalc_CalculateModelMatrix(OpenTK_Vector3d_OpenTK_Vector3d_double)_camerarotation'></a>
`camerarotation` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GLMatrixCalc_CalculateProjectionMatrix()'></a>
***
### GLMatrixCalc.CalculateProjectionMatrix() Method
Calculate the Projection matrix - projects the 3d model space to the 2D screen
```csharp
public void CalculateProjectionMatrix();
```
  
<a name='GLOFC_GLMatrixCalc_FovScale(bool)'></a>
***
### GLMatrixCalc.FovScale(bool) Method
Scale the FOV in a direction
```csharp
public bool FovScale(bool direction);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_FovScale(bool)_direction'></a>
`direction` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMatrixCalc_IsNormalisedClipSpaceInView(OpenTK_Vector4)'></a>
***
### GLMatrixCalc.IsNormalisedClipSpaceInView(Vector4) Method
Is in normalised clip space?
```csharp
public bool IsNormalisedClipSpaceInView(OpenTK.Vector4 clipspace);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_IsNormalisedClipSpaceInView(OpenTK_Vector4)_clipspace'></a>
`clipspace` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMatrixCalc_MatrixScreenCoordToClipSpace()'></a>
***
### GLMatrixCalc.MatrixScreenCoordToClipSpace() Method
Get the matrix4 to translate screen co-ords to clip space
```csharp
public virtual OpenTK.Matrix4 MatrixScreenCoordToClipSpace();
```
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GLMatrixCalc_NormalisedClipSpaceToViewPortScreenCoord(OpenTK_Vector4)'></a>
***
### GLMatrixCalc.NormalisedClipSpaceToViewPortScreenCoord(Vector4) Method
World->viewport co-ord, W = 0 if in view. 0,0 = top left to match normal windows co-ords
```csharp
public OpenTK.Vector4 NormalisedClipSpaceToViewPortScreenCoord(OpenTK.Vector4 clipspace);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_NormalisedClipSpaceToViewPortScreenCoord(OpenTK_Vector4)_clipspace'></a>
`clipspace` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLMatrixCalc_NormalisedClipSpaceToWindowCoord(OpenTK_Vector4)'></a>
***
### GLMatrixCalc.NormalisedClipSpaceToWindowCoord(Vector4) Method
World->window co-ord, W = 0 if in view. 0,0 = top left to match normal windows co-ords
```csharp
public OpenTK.Vector4 NormalisedClipSpaceToWindowCoord(OpenTK.Vector4 clipspace);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_NormalisedClipSpaceToWindowCoord(OpenTK_Vector4)_clipspace'></a>
`clipspace` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLMatrixCalc_ResizeViewPort(object_System_Drawing_Size)'></a>
***
### GLMatrixCalc.ResizeViewPort(object, Size) Method
Resize view port to newsize.
```csharp
public virtual void ResizeViewPort(object sender, System.Drawing.Size newsize);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_ResizeViewPort(object_System_Drawing_Size)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_GLMatrixCalc_ResizeViewPort(object_System_Drawing_Size)_newsize'></a>
`newsize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
  
  
<a name='GLOFC_GLMatrixCalc_SetViewPort()'></a>
***
### GLMatrixCalc.SetViewPort() Method
Set the view port into openGL
```csharp
public void SetViewPort();
```
  
<a name='GLOFC_GLMatrixCalc_WorldToNormalisedClipSpace(OpenTK_Vector4)'></a>
***
### GLMatrixCalc.WorldToNormalisedClipSpace(Vector4) Method
World pos -> normalised clip space  
```csharp
public OpenTK.Vector4 WorldToNormalisedClipSpace(OpenTK.Vector4 worldpos);
```
##### Parameters
<a name='GLOFC_GLMatrixCalc_WorldToNormalisedClipSpace(OpenTK_Vector4)_worldpos'></a>
`worldpos` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
