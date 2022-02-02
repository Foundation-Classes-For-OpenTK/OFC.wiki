##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
***
### PositionCamerad Class
Holds position (lookat, eye) and camera direction  
```csharp
public class PositionCamerad
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PositionCamerad  
***
# Fields
<a name='GLOFC_Controller_PositionCamerad_ZoomMax'></a>
***
### PositionCamerad.ZoomMax Field
Maximum zoom 
```csharp
public double ZoomMax;
```
##### Field Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_Controller_PositionCamerad_ZoomMin'></a>
***
### PositionCamerad.ZoomMin Field
Minimum zoom 
```csharp
public double ZoomMin;
```
##### Field Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_Controller_PositionCamerad_ZoomScaling'></a>
***
### PositionCamerad.ZoomScaling Field
Scaling for using zoom direction scaling
```csharp
public double ZoomScaling;
```
##### Field Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
***
# Properties
<a name='GLOFC_Controller_PositionCamerad_CameraDirection'></a>
***
### PositionCamerad.CameraDirection Property
Camera position in degrees  
camera.x rotates around X, counterclockwise, = 0 (up), 90 = (forward), 180 (down)  
camera.y rotates around Y, counterclockwise, = 0 (forward), 90 = (to left), 180 (back), -90 (to right)  
```csharp
public OpenTK.Vector2d CameraDirection { get; set; }
```
##### Property Value
[OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')
  
<a name='GLOFC_Controller_PositionCamerad_CameraRotation'></a>
***
### PositionCamerad.CameraRotation Property
Camera Rotation around its axis
```csharp
public double CameraRotation { get; set; }
```
##### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_Controller_PositionCamerad_EyeDistance'></a>
***
### PositionCamerad.EyeDistance Property
Eye distance 
```csharp
public double EyeDistance { get; }
```
##### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_Controller_PositionCamerad_EyePosition'></a>
***
### PositionCamerad.EyePosition Property
Eye position 
```csharp
public OpenTK.Vector3d EyePosition { get; }
```
##### Property Value
[OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')
  
<a name='GLOFC_Controller_PositionCamerad_InSlew'></a>
***
### PositionCamerad.InSlew Property
Are we slewing? 
```csharp
public bool InSlew { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_Controller_PositionCamerad_LookAt'></a>
***
### PositionCamerad.LookAt Property
Lookat position 
```csharp
public OpenTK.Vector3d LookAt { get; }
```
##### Property Value
[OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')
  
<a name='GLOFC_Controller_PositionCamerad_StringPositionCamera'></a>
***
### PositionCamerad.StringPositionCamera Property
Return a string representation of lookat, eyeposition, camera rotation 
```csharp
public string StringPositionCamera { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_Controller_PositionCamerad_Zoom1Distance'></a>
***
### PositionCamerad.Zoom1Distance Property
Distance at zoom 1
```csharp
public double Zoom1Distance { get; set; }
```
##### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_Controller_PositionCamerad_ZoomFactor'></a>
***
### PositionCamerad.ZoomFactor Property
Zoom factor. At zoom factor 1, distance is Zoom1Distance 
```csharp
public double ZoomFactor { get; set; }
```
##### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
***
# Methods
<a name='GLOFC_Controller_PositionCamerad_DoSlew(int)'></a>
***
### PositionCamerad.DoSlew(int) Method
Execute slews. 
```csharp
public void DoSlew(int msticks);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_DoSlew(int)_msticks'></a>
`msticks` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_Controller_PositionCamerad_GoTo(OpenTK_Vector3d_double_double)'></a>
***
### PositionCamerad.GoTo(Vector3d, double, double) Method
Slew to lookat position. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void GoTo(OpenTK.Vector3d gotopos, double timeslewsec=0.0, double unitspersecond=10000.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_GoTo(OpenTK_Vector3d_double_double)_gotopos'></a>
`gotopos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_GoTo(OpenTK_Vector3d_double_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoTo(OpenTK_Vector3d_double_double)_unitspersecond'></a>
`unitspersecond` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(double_double)'></a>
***
### PositionCamerad.GoToZoom(double, double) Method
Goto to zoom. Time = 0 immediate, less than 0 estimate, else seconds 
```csharp
public void GoToZoom(double z, double timetozoom=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(double_double)_z'></a>
`z` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(double_double)_timetozoom'></a>
`timetozoom` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(OpenTK_Vector3d_double_double_double)'></a>
***
### PositionCamerad.GoToZoom(Vector3d, double, double, double) Method
Go to and zoom in. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic
```csharp
public void GoToZoom(OpenTK.Vector3d gotopos, double zoom, double timeslewsec=0.0, double unitspersecond=10000.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(OpenTK_Vector3d_double_double_double)_gotopos'></a>
`gotopos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(OpenTK_Vector3d_double_double_double)_zoom'></a>
`zoom` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(OpenTK_Vector3d_double_double_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoom(OpenTK_Vector3d_double_double_double)_unitspersecond'></a>
`unitspersecond` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)'></a>
***
### PositionCamerad.GoToZoomPan(Vector3d, Vector2d, double, double, double) Method
Go to and zoom in and pan. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic
```csharp
public void GoToZoomPan(OpenTK.Vector3d gotopos, OpenTK.Vector2d cameradir, double zoom, double timeslewsec=0.0, double unitspersecond=10000.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)_gotopos'></a>
`gotopos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)_cameradir'></a>
`cameradir` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)_zoom'></a>
`zoom` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_GoToZoomPan(OpenTK_Vector3d_OpenTK_Vector2d_double_double_double)_unitspersecond'></a>
`unitspersecond` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_IsMoved(double_double)'></a>
***
### PositionCamerad.IsMoved(double, double) Method
Has distance tracker detected movement 
```csharp
public bool IsMoved(double minmovement=0.10000000149011612, double cameramove=1.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_IsMoved(double_double)_minmovement'></a>
`minmovement` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_IsMoved(double_double)_cameramove'></a>
`cameramove` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamerad_KillSlew()'></a>
***
### PositionCamerad.KillSlew() Method
Kill all slews 
```csharp
public void KillSlew();
```
  
<a name='GLOFC_Controller_PositionCamerad_MoveLookAt(OpenTK_Vector3d_bool)'></a>
***
### PositionCamerad.MoveLookAt(Vector3d, bool) Method
Move look at to value, with optional kill slew 
```csharp
public void MoveLookAt(OpenTK.Vector3d value, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_MoveLookAt(OpenTK_Vector3d_bool)_value'></a>
`value` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_MoveLookAt(OpenTK_Vector3d_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_PositionCamerad_Pan(OpenTK_Vector2d_double)'></a>
***
### PositionCamerad.Pan(Vector2d, double) Method
Pan to camera position, time = 0 immediate, less than 0 estimate, else time to slew in seconds
```csharp
public void Pan(OpenTK.Vector2d newcamerapos, double timeslewsec=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_Pan(OpenTK_Vector2d_double)_newcamerapos'></a>
`newcamerapos` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_Pan(OpenTK_Vector2d_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_PanTo(OpenTK_Vector3d_double)'></a>
***
### PositionCamerad.PanTo(Vector3d, double) Method
Pan to target, time = 0 immediate, else time to slew
```csharp
public void PanTo(OpenTK.Vector3d target, double timeslewsec=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_PanTo(OpenTK_Vector3d_double)_target'></a>
`target` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_PanTo(OpenTK_Vector3d_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_PanZoomTo(OpenTK_Vector3d_double_double)'></a>
***
### PositionCamerad.PanZoomTo(Vector3d, double, double) Method
Pan to and zoom to target, time = 0 immediate, else time to slew in seconds
```csharp
public void PanZoomTo(OpenTK.Vector3d target, double zoom, double timeslewsec=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_PanZoomTo(OpenTK_Vector3d_double_double)_target'></a>
`target` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_PanZoomTo(OpenTK_Vector3d_double_double)_zoom'></a>
`zoom` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_PanZoomTo(OpenTK_Vector3d_double_double)_timeslewsec'></a>
`timeslewsec` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_ResetDifferenceTracker()'></a>
***
### PositionCamerad.ResetDifferenceTracker() Method
Reset difference tracker
```csharp
public void ResetDifferenceTracker();
```
  
<a name='GLOFC_Controller_PositionCamerad_RotateCamera(OpenTK_Vector2d_double_bool)'></a>
***
### PositionCamerad.RotateCamera(Vector2d, double, bool) Method
Rotate camera by an amount.  If changelookat = true, we move the lookat, else we move the eye
```csharp
public bool RotateCamera(OpenTK.Vector2d addazel, double addzrot, bool changelookat);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_RotateCamera(OpenTK_Vector2d_double_bool)_addazel'></a>
`addazel` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_RotateCamera(OpenTK_Vector2d_double_bool)_addzrot'></a>
`addzrot` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_RotateCamera(OpenTK_Vector2d_double_bool)_changelookat'></a>
`changelookat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamerad_SetEyePositionFromLookat(OpenTK_Vector2d_double)'></a>
***
### PositionCamerad.SetEyePositionFromLookat(Vector2d, double) Method
Set eye position from lookat given camera direction and distance
```csharp
public void SetEyePositionFromLookat(OpenTK.Vector2d cameradirdegreesp, double distance);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetEyePositionFromLookat(OpenTK_Vector2d_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetEyePositionFromLookat(OpenTK_Vector2d_double)_distance'></a>
`distance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_SetLookatPositionFromEye(OpenTK_Vector2d_double)'></a>
***
### PositionCamerad.SetLookatPositionFromEye(Vector2d, double) Method
Set lookat position from eye given camera direction and distance 
```csharp
public void SetLookatPositionFromEye(OpenTK.Vector2d cameradirdegreesp, double distance);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetLookatPositionFromEye(OpenTK_Vector2d_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetLookatPositionFromEye(OpenTK_Vector2d_double)_distance'></a>
`distance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_double)'></a>
***
### PositionCamerad.SetPositionCamera(Vector3d, Vector3d, double) Method
Set camera by lookat, eyeposition, and camera rotation
```csharp
public void SetPositionCamera(OpenTK.Vector3d lookp, OpenTK.Vector3d eyeposp, double camerarotp=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_double)_lookp'></a>
`lookp` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_double)_eyeposp'></a>
`eyeposp` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_double)_camerarotp'></a>
`camerarotp` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(string)'></a>
***
### PositionCamerad.SetPositionCamera(string) Method
Set camera lookat, eyeposition, camera rotation from string 
```csharp
public bool SetPositionCamera(string s);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetPositionCamera(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionDistance(OpenTK_Vector3d_OpenTK_Vector2d_double_double)'></a>
***
### PositionCamerad.SetPositionDistance(Vector3d, Vector2d, double, double) Method
Set camera by lookat, camera direction, distance and camera rotation
```csharp
public void SetPositionDistance(OpenTK.Vector3d lookp, OpenTK.Vector2d cameradirdegreesp, double distance, double camerarotp=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetPositionDistance(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_lookp'></a>
`lookp` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionDistance(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionDistance(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_distance'></a>
`distance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionDistance(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_camerarotp'></a>
`camerarotp` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionZoom(OpenTK_Vector3d_OpenTK_Vector2d_double_double)'></a>
***
### PositionCamerad.SetPositionZoom(Vector3d, Vector2d, double, double) Method
Set camera by lookat, camera direction, zoom and camera rotation
```csharp
public void SetPositionZoom(OpenTK.Vector3d lookp, OpenTK.Vector2d cameradirdegreesp, double zoom, double camerarotp=0.0);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_SetPositionZoom(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_lookp'></a>
`lookp` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionZoom(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionZoom(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_zoom'></a>
`zoom` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_PositionCamerad_SetPositionZoom(OpenTK_Vector3d_OpenTK_Vector2d_double_double)_camerarotp'></a>
`camerarotp` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_Translate(OpenTK_Vector3d_bool)'></a>
***
### PositionCamerad.Translate(Vector3d, bool) Method
Translate eye and lookout 
```csharp
public void Translate(OpenTK.Vector3d pos, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_Translate(OpenTK_Vector3d_bool)_pos'></a>
`pos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_PositionCamerad_Translate(OpenTK_Vector3d_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_PositionCamerad_Zoom(double)'></a>
***
### PositionCamerad.Zoom(double) Method
Goto Zoom 
```csharp
public void Zoom(double newzoomfactor);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_Zoom(double)_newzoomfactor'></a>
`newzoomfactor` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_Controller_PositionCamerad_ZoomScale(bool)'></a>
***
### PositionCamerad.ZoomScale(bool) Method
Scale zoom in a direction (true = increase) 
```csharp
public void ZoomScale(bool direction);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamerad_ZoomScale(bool)_direction'></a>
`direction` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
