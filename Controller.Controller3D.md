##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
***
### Controller3D Class
Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.  
Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield   
Attaches to a GLWindowControl and hooks its events to provide control   
```csharp
public class Controller3D : GLOFC.Controller.Controller3DBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Controller3DBase](GLOFC_Controller_Controller3DBase 'GLOFC.Controller.Controller3DBase') &#129106; Controller3D  
***
# Properties
<a name='GLOFC_Controller_Controller3D_PaintObjects'></a>
***
### Controller3D.PaintObjects Property
Callback to paint your objects at invalidation of window. Ulong is time in milliseconds 
```csharp
public System.Action<GLOFC.Controller.Controller3D,ulong> PaintObjects { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Controller3D](GLOFC_Controller_Controller3D 'GLOFC.Controller.Controller3D')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_Controller_Controller3D_PosCamera'></a>
***
### Controller3D.PosCamera Property
Position camera object for this controller 
```csharp
public GLOFC.Controller.PositionCamera PosCamera { get; set; }
```
##### Property Value
[PositionCamera](Controller.PositionCamera 'GLOFC.Controller.PositionCamera')
  
<a name='GLOFC_Controller_Controller3D_ZoomDistance'></a>
***
### Controller3D.ZoomDistance Property
Get or set zoom distance 
```csharp
public float ZoomDistance { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_Controller_Controller3D_ChangePerspectiveMode(bool)'></a>
***
### Controller3D.ChangePerspectiveMode(bool) Method
Set Perpective mode (true) or Othographic mode (false) 
```csharp
public void ChangePerspectiveMode(bool on);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_ChangePerspectiveMode(bool)_on'></a>
`on` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)'></a>
***
### Controller3D.HandleKeyboardSlews(bool, Action&lt;KeyboardMonitor&gt;) Method
Owner should call this at regular intervals.  
Handle keyboard, handle other keys if required  
Does not call any GL functions - only affects Matrixcalc  
```csharp
public void HandleKeyboardSlews(bool activated, System.Action<GLOFC.Controller.KeyboardMonitor> handleotherkeys=null);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_activated'></a>
`activated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_handleotherkeys'></a>
`handleotherkeys` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__float_float)'></a>
***
### Controller3D.HandleKeyboardSlewsAndInvalidateIfMoved(bool, Action&lt;KeyboardMonitor&gt;, float, float) Method
Owner should call this at regular intervals.  
Handle keyboard, handle other keys if required, and invalidates if moved.  
Does not call any GL functions - only affects Matrixcalc  
```csharp
public bool HandleKeyboardSlewsAndInvalidateIfMoved(bool activated, System.Action<GLOFC.Controller.KeyboardMonitor> handleotherkeys=null, float minmove=0.01f, float mincamera=1f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__float_float)_activated'></a>
`activated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__float_float)_handleotherkeys'></a>
`handleotherkeys` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__float_float)_minmove'></a>
`minmove` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__float_float)_mincamera'></a>
`mincamera` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_MoveLookAt(OpenTK_Vector3_bool)'></a>
***
### Controller3D.MoveLookAt(Vector3, bool) Method
Move the look at position, eye position tracks to it
```csharp
public void MoveLookAt(OpenTK.Vector3 pos, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_MoveLookAt(OpenTK_Vector3_bool)_pos'></a>
`pos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_MoveLookAt(OpenTK_Vector3_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3D_Pan(OpenTK_Vector2_float)'></a>
***
### Controller3D.Pan(Vector2, float) Method
Pan to this camera position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void Pan(OpenTK.Vector2 pos, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_Pan(OpenTK_Vector2_float)_pos'></a>
`pos` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_Controller_Controller3D_Pan(OpenTK_Vector2_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_PanTo(OpenTK_Vector3_float)'></a>
***
### Controller3D.PanTo(Vector3, float) Method
Pan to look at this position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void PanTo(OpenTK.Vector3 normtarget, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_PanTo(OpenTK_Vector3_float)_normtarget'></a>
`normtarget` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_PanTo(OpenTK_Vector3_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_PanZoomTo(OpenTK_Vector3_float_float)'></a>
***
### Controller3D.PanZoomTo(Vector3, float, float) Method
Pan and zoom to look at this position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void PanZoomTo(OpenTK.Vector3 normtarget, float zoom, float time=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_PanZoomTo(OpenTK_Vector3_float_float)_normtarget'></a>
`normtarget` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_PanZoomTo(OpenTK_Vector3_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_PanZoomTo(OpenTK_Vector3_float_float)_time'></a>
`time` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_RecalcMatrices()'></a>
***
### Controller3D.RecalcMatrices() Method
Recalculate matrix - only use if changed a fundamental in matrixcalc 
```csharp
public void RecalcMatrices();
```
  
<a name='GLOFC_Controller_Controller3D_RecalcMatrixIfMoved(float_float)'></a>
***
### Controller3D.RecalcMatrixIfMoved(float, float) Method
Recalc matrix if moved 
```csharp
public bool RecalcMatrixIfMoved(float minmove=0.01f, float mincamera=1f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_RecalcMatrixIfMoved(float_float)_minmove'></a>
`minmove` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_RecalcMatrixIfMoved(float_float)_mincamera'></a>
`mincamera` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_Redraw()'></a>
***
### Controller3D.Redraw() Method
Redraw scene 
```csharp
public void Redraw();
```
  
<a name='GLOFC_Controller_Controller3D_Redraw(int)'></a>
***
### Controller3D.Redraw(int) Method
Debug only - redraw these number of times and return time in ms
```csharp
public long Redraw(int times);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_Redraw(int)_times'></a>
`times` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_Controller_Controller3D_SetCameraDir(OpenTK_Vector2)'></a>
***
### Controller3D.SetCameraDir(Vector2) Method
Set the camera direction 
```csharp
public void SetCameraDir(OpenTK.Vector2 pos);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_SetCameraDir(OpenTK_Vector2)_pos'></a>
`pos` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
  
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### Controller3D.SetPositionCamera(Vector3, Vector3, float) Method
Set the position, lookat, eyepos, camerarotation 
```csharp
public void SetPositionCamera(OpenTK.Vector3 lookat, OpenTK.Vector3 eyepos, float camerarot);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_eyepos'></a>
`eyepos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(OpenTK_Vector3_OpenTK_Vector3_float)_camerarot'></a>
`camerarot` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(string)'></a>
***
### Controller3D.SetPositionCamera(string) Method
Set position camera (lookat and eye) from this setting string
```csharp
public bool SetPositionCamera(string s);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_SetPositionCamera(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPosition(OpenTK_Vector3_float_float)'></a>
***
### Controller3D.SlewToPosition(Vector3, float, float) Method
Slew to lookat position. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void SlewToPosition(OpenTK.Vector3 normpos, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_SlewToPosition(OpenTK_Vector3_float_float)_normpos'></a>
`normpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPosition(OpenTK_Vector3_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPosition(OpenTK_Vector3_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_SlewToPositionZoom(OpenTK_Vector3_float_float_float)'></a>
***
### Controller3D.SlewToPositionZoom(Vector3, float, float, float) Method
Slew to lookat position and zoom. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void SlewToPositionZoom(OpenTK.Vector3 normpos, float zoom, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_SlewToPositionZoom(OpenTK_Vector3_float_float_float)_normpos'></a>
`normpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPositionZoom(OpenTK_Vector3_float_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPositionZoom(OpenTK_Vector3_float_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_SlewToPositionZoom(OpenTK_Vector3_float_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### Controller3D.Start(GLMatrixCalc, PositionCamera, GLWindowControl, Vector3, Vector3, float) Method
Start the class with this matrixcalc and position camera. Pass the GL window control, and the initial lookat/cameradirection and zoom   
           The controller implements the following eye and lookat control:  
             
           Mouse:  
           * Left Hold and drag: Rotate camera in Elevation and Azimuth  
           * Right Hold and drag: Translate Lookat/Eye on the XZ plane (left/right/forward/backwards)  
           * Left+Right Hold and drag: Translate Lookat/Eye on the YX plane (up/down)  
             
           Key mapping for Translate:  
           * Ctrl M = Change Y hold mode  
           * Left Key, A = Left (X)  
           * Right Key, D = Right (X)  
           * Up Key, W = Forward (Z)  
           * Down Key, S = Backward (Z)  
           * Page Up Key, R = Up (Y)  
           * Page Down Key, F = Down (Y)  
           Shift doubles the speed when combined.  
             
           Key mapping for Zoom:  
           * Numpad +, M = Zoom in  
           * Numpad -, N = Zoom out  
           * Ctrl 1-9 Zoom to set distance  
             
           Key mapping for camera:  
           * Numpad 8, T = Pitch up (Elevation)  
           * Numpad 2, G = Pitch down (Elevation)  
           * Numpad 4, Q = Turn left (Azimuth)  
           * Numpad 6, E = Turn right (Azimuth)  
           * Numpad 9 Rotate camera left  
           * Numpad 3 Rotate camera right  
           Shift doubles the speed when combined.       
           
```csharp
public void Start(GLOFC.GLMatrixCalc mc, GLOFC.Controller.PositionCamera pc, GLOFC.GLWindowControl win, OpenTK.Vector3 lookat, OpenTK.Vector3 cameradirdegrees, float zoomn);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_mc'></a>
`mc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_pc'></a>
`pc` [PositionCamera](Controller.PositionCamera 'GLOFC.Controller.PositionCamera')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamera_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)'></a>
***
### Controller3D.Start(GLMatrixCalc, GLWindowControl, Vector3, Vector3, float, bool, bool) Method
Start the class with this matrixcalc. Pass the GL window control, and the initial lookat/cameradirection and zoom.  
           Control if registration of mouse and keyboard UI is performed with GL window control  
           
```csharp
public void Start(GLOFC.GLMatrixCalc mc, GLOFC.GLWindowControl win, OpenTK.Vector3 lookat, OpenTK.Vector3 cameradirdegrees, float zoomn, bool registermouseui=true, bool registerkeyui=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_mc'></a>
`mc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_registermouseui'></a>
`registermouseui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_registerkeyui'></a>
`registerkeyui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)'></a>
***
### Controller3D.Start(GLWindowControl, Vector3, Vector3, float, bool, bool) Method
Start the class. Pass the GL window control, and the initial lookat/cameradirection and zoom.  
           Control if registration of mouse and keyboard UI is performed with GL window control  
           
```csharp
public void Start(GLOFC.GLWindowControl win, OpenTK.Vector3 lookat, OpenTK.Vector3 cameradirdegrees, float zoomn, bool registermouseui=true, bool registerkeyui=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_registermouseui'></a>
`registermouseui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3D_Start(GLOFC_GLWindowControl_OpenTK_Vector3_OpenTK_Vector3_float_bool_bool)_registerkeyui'></a>
`registerkeyui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3D_TranslatePosition(OpenTK_Vector3_bool)'></a>
***
### Controller3D.TranslatePosition(Vector3, bool) Method
Translate the eye and look. 
```csharp
public void TranslatePosition(OpenTK.Vector3 posx, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3D_TranslatePosition(OpenTK_Vector3_bool)_posx'></a>
`posx` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_Controller_Controller3D_TranslatePosition(OpenTK_Vector3_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
