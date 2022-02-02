##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
***
### PositionCamera Class
Holds position (lookat, eye) and camera direction  
```csharp
public class PositionCamera
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PositionCamera  
***
# Fields
<a name='GLOFC_Controller_PositionCamera_ZoomMax'></a>
***
### PositionCamera.ZoomMax Field
Maximum zoom 
```csharp
public float ZoomMax;
```
##### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_PositionCamera_ZoomMin'></a>
***
### PositionCamera.ZoomMin Field
Minimum zoom 
```csharp
public float ZoomMin;
```
##### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_PositionCamera_ZoomScaling'></a>
***
### PositionCamera.ZoomScaling Field
Scaling for using zoom direction scaling
```csharp
public float ZoomScaling;
```
##### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Properties
<a name='GLOFC_Controller_PositionCamera_CameraDirection'></a>
***
### PositionCamera.CameraDirection Property
Camera position in degrees  
* camera.x rotates around the x axis (elevation) and camera.y rotates around the y axis (aziumth)  
* camera.x rotates around the x axis (elevation) and camera.y rotates around the y axis (aziumth)  
* Elevation: 0 is straignt up, 180 is straight down, 90 is level  
* Azimuth in opengl +Z towards the viewer: 180 is straight forward, 0 is straight back  
* Azimuth in +Z away from the viewer: 0 is straight forward, 180 is straight back  
```csharp
public OpenTK.Vector2 CameraDirection { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
<a name='GLOFC_Controller_PositionCamera_CameraRotation'></a>
***
### PositionCamera.CameraRotation Property
Camera Rotation around its axis
```csharp
public float CameraRotation { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_PositionCamera_EyeDistance'></a>
***
### PositionCamera.EyeDistance Property
Eye distance 
```csharp
public float EyeDistance { get; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_PositionCamera_EyePosition'></a>
***
### PositionCamera.EyePosition Property
Eye position 
```csharp
public OpenTK.Vector3 EyePosition { get; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_Controller_PositionCamera_InSlew'></a>
***
### PositionCamera.InSlew Property
Are we slewing? 
```csharp
public bool InSlew { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_Controller_PositionCamera_LookAt'></a>
***
### PositionCamera.LookAt Property
Lookat position 
```csharp
public OpenTK.Vector3 LookAt { get; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_Controller_PositionCamera_StringPositionCamera'></a>
***
### PositionCamera.StringPositionCamera Property
Return a string representation of lookat, eyeposition, camera rotation 
```csharp
public string StringPositionCamera { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_Controller_PositionCamera_Zoom1Distance'></a>
***
### PositionCamera.Zoom1Distance Property
Distance at zoom 1
```csharp
public float Zoom1Distance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_PositionCamera_ZoomFactor'></a>
***
### PositionCamera.ZoomFactor Property
Zoom factor. At zoom factor 1, distance is Zoom1Distance 
```csharp
public float ZoomFactor { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_Controller_PositionCamera_DoSlew(int)'></a>
***
### PositionCamera.DoSlew(int) Method
Execute slews. 
```csharp
public void DoSlew(int msticks);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_DoSlew(int)_msticks'></a>
`msticks` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_Controller_PositionCamera_GoTo(OpenTK_Vector3_float_float)'></a>
***
### PositionCamera.GoTo(Vector3, float, float) Method
Slew to lookat position. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void GoTo(OpenTK.Vector3 gotopos, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_GoTo(OpenTK_Vector3_float_float)_gotopos'></a>
`gotopos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_GoTo(OpenTK_Vector3_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoTo(OpenTK_Vector3_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(float_float)'></a>
***
### PositionCamera.GoToZoom(float, float) Method
Goto to zoom. Time = 0 immediate, less than 0 estimate, else seconds 
```csharp
public void GoToZoom(float z, float timetozoom=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_GoToZoom(float_float)_z'></a>
`z` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(float_float)_timetozoom'></a>
`timetozoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(OpenTK_Vector3_float_float_float)'></a>
***
### PositionCamera.GoToZoom(Vector3, float, float, float) Method
Go to and zoom in. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic
```csharp
public void GoToZoom(OpenTK.Vector3 gotopos, float zoom, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_GoToZoom(OpenTK_Vector3_float_float_float)_gotopos'></a>
`gotopos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(OpenTK_Vector3_float_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(OpenTK_Vector3_float_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoom(OpenTK_Vector3_float_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)'></a>
***
### PositionCamera.GoToZoomPan(Vector3, Vector2, float, float, float) Method
Go to and zoom in and pan. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic
```csharp
public void GoToZoomPan(OpenTK.Vector3 gotopos, OpenTK.Vector2 cameradir, float zoom, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)_gotopos'></a>
`gotopos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)_cameradir'></a>
`cameradir` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_GoToZoomPan(OpenTK_Vector3_OpenTK_Vector2_float_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_IsMoved(float_float)'></a>
***
### PositionCamera.IsMoved(float, float) Method
Has distance tracker detected movement 
```csharp
public bool IsMoved(float minmovement=0.1f, float cameramove=1f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_IsMoved(float_float)_minmovement'></a>
`minmovement` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_IsMoved(float_float)_cameramove'></a>
`cameramove` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamera_KillSlew()'></a>
***
### PositionCamera.KillSlew() Method
Kill all slews 
```csharp
public void KillSlew();
```
  
<a name='GLOFC_Controller_PositionCamera_MoveLookAt(OpenTK_Vector3_bool)'></a>
***
### PositionCamera.MoveLookAt(Vector3, bool) Method
Move look at to value, with optional kill slew 
```csharp
public void MoveLookAt(OpenTK.Vector3 value, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_MoveLookAt(OpenTK_Vector3_bool)_value'></a>
`value` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_MoveLookAt(OpenTK_Vector3_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_PositionCamera_Pan(OpenTK_Vector2_float)'></a>
***
### PositionCamera.Pan(Vector2, float) Method
Pan to camera position, time = 0 immediate, less than 0 estimate, else time to slew in seconds
```csharp
public void Pan(OpenTK.Vector2 newcamerapos, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_Pan(OpenTK_Vector2_float)_newcamerapos'></a>
`newcamerapos` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_Pan(OpenTK_Vector2_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_PanTo(OpenTK_Vector3_float)'></a>
***
### PositionCamera.PanTo(Vector3, float) Method
Pan to target, time = 0 immediate, else time to slew in seconds
```csharp
public void PanTo(OpenTK.Vector3 target, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_PanTo(OpenTK_Vector3_float)_target'></a>
`target` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_PanTo(OpenTK_Vector3_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_PanZoomTo(OpenTK_Vector3_float_float)'></a>
***
### PositionCamera.PanZoomTo(Vector3, float, float) Method
Pan to and zoom to target, time = 0 immediate, else time to slew in seconds
```csharp
public void PanZoomTo(OpenTK.Vector3 target, float zoom, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_PanZoomTo(OpenTK_Vector3_float_float)_target'></a>
`target` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_PanZoomTo(OpenTK_Vector3_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_PanZoomTo(OpenTK_Vector3_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_ResetDifferenceTracker()'></a>
***
### PositionCamera.ResetDifferenceTracker() Method
Reset difference tracker
```csharp
public void ResetDifferenceTracker();
```
  
<a name='GLOFC_Controller_PositionCamera_RotateCamera(OpenTK_Vector2_float_bool)'></a>
***
### PositionCamera.RotateCamera(Vector2, float, bool) Method
Rotate camera by an amount.  If changelookat = true, we move the lookat, else we move the eye
```csharp
public bool RotateCamera(OpenTK.Vector2 addazel, float addzrot, bool changelookat);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_RotateCamera(OpenTK_Vector2_float_bool)_addazel'></a>
`addazel` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_RotateCamera(OpenTK_Vector2_float_bool)_addzrot'></a>
`addzrot` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_RotateCamera(OpenTK_Vector2_float_bool)_changelookat'></a>
`changelookat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamera_SetEyePositionFromLookat(OpenTK_Vector2_float)'></a>
***
### PositionCamera.SetEyePositionFromLookat(Vector2, float) Method
Set eye position from lookat given camera direction and distance
```csharp
public void SetEyePositionFromLookat(OpenTK.Vector2 cameradirdegreesp, float distance);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetEyePositionFromLookat(OpenTK_Vector2_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_SetEyePositionFromLookat(OpenTK_Vector2_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_SetLookatPositionFromEye(OpenTK_Vector2_float)'></a>
***
### PositionCamera.SetLookatPositionFromEye(Vector2, float) Method
Set lookat position from eye given camera direction and distance 
```csharp
public void SetLookatPositionFromEye(OpenTK.Vector2 cameradirdegreesp, float distance);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetLookatPositionFromEye(OpenTK_Vector2_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_SetLookatPositionFromEye(OpenTK_Vector2_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### PositionCamera.SetPositionCamera(Vector3, Vector3, float) Method
Set camera by lookat, eyeposition, and camera rotation
```csharp
public void SetPositionCamera(OpenTK.Vector3 lookp, OpenTK.Vector3 eyeposp, float camerarotp=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_lookp'></a>
`lookp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_eyeposp'></a>
`eyeposp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_camerarotp'></a>
`camerarotp` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(string)'></a>
***
### PositionCamera.SetPositionCamera(string) Method
Set camera lookat, eyeposition, camera rotation from string 
```csharp
public bool SetPositionCamera(string s);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetPositionCamera(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionDistance(OpenTK_Vector3_OpenTK_Vector2_float_float)'></a>
***
### PositionCamera.SetPositionDistance(Vector3, Vector2, float, float) Method
Set camera by lookat, camera direction, distance and camera rotation
```csharp
public void SetPositionDistance(OpenTK.Vector3 lookp, OpenTK.Vector2 cameradirdegreesp, float distance, float camerarotp=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetPositionDistance(OpenTK_Vector3_OpenTK_Vector2_float_float)_lookp'></a>
`lookp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionDistance(OpenTK_Vector3_OpenTK_Vector2_float_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionDistance(OpenTK_Vector3_OpenTK_Vector2_float_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionDistance(OpenTK_Vector3_OpenTK_Vector2_float_float)_camerarotp'></a>
`camerarotp` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionZoom(OpenTK_Vector3_OpenTK_Vector2_float_float)'></a>
***
### PositionCamera.SetPositionZoom(Vector3, Vector2, float, float) Method
Set camera by lookat, camera direction, zoom and camera rotation
```csharp
public void SetPositionZoom(OpenTK.Vector3 lookp, OpenTK.Vector2 cameradirdegreesp, float zoom, float camerarotp=0f);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_SetPositionZoom(OpenTK_Vector3_OpenTK_Vector2_float_float)_lookp'></a>
`lookp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionZoom(OpenTK_Vector3_OpenTK_Vector2_float_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionZoom(OpenTK_Vector3_OpenTK_Vector2_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_PositionCamera_SetPositionZoom(OpenTK_Vector3_OpenTK_Vector2_float_float)_camerarotp'></a>
`camerarotp` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_Translate(OpenTK_Vector3_bool)'></a>
***
### PositionCamera.Translate(Vector3, bool) Method
Translate eye and lookout 
```csharp
public void Translate(OpenTK.Vector3 pos, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_Translate(OpenTK_Vector3_bool)_pos'></a>
`pos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_PositionCamera_Translate(OpenTK_Vector3_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_PositionCamera_Zoom(float)'></a>
***
### PositionCamera.Zoom(float) Method
Goto Zoom 
```csharp
public void Zoom(float newzoomfactor);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_Zoom(float)_newzoomfactor'></a>
`newzoomfactor` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_PositionCamera_ZoomScale(bool)'></a>
***
### PositionCamera.ZoomScale(bool) Method
Scale zoom in a direction (true = increase) 
```csharp
public void ZoomScale(bool direction);
```
##### Parameters
<a name='GLOFC_Controller_PositionCamera_ZoomScale(bool)_direction'></a>
`direction` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
