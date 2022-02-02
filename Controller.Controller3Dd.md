##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
***
### Controller3Dd Class
Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.  
Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield   
Attaches to a GLWindowControl and hooks its events to provide control   
```csharp
public class Controller3Dd : GLOFC.Controller.Controller3DBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Controller3DBase](GLOFC_Controller_Controller3DBase 'GLOFC.Controller.Controller3DBase') &#129106; Controller3Dd  
***
# Properties
<a name='GLOFC_Controller_Controller3Dd_PaintObjects'></a>
***
### Controller3Dd.PaintObjects Property
Callback to paint your objects at invalidation of window. Ulong is time in milliseconds 
```csharp
public System.Action<GLOFC.Controller.Controller3Dd,ulong> PaintObjects { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Controller3Dd](GLOFC_Controller_Controller3Dd 'GLOFC.Controller.Controller3Dd')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_Controller_Controller3Dd_PosCamera'></a>
***
### Controller3Dd.PosCamera Property
Position camera object for this controller 
```csharp
public GLOFC.Controller.PositionCamerad PosCamera { get; set; }
```
##### Property Value
[PositionCamerad](Controller.PositionCamerad 'GLOFC.Controller.PositionCamerad')
  
<a name='GLOFC_Controller_Controller3Dd_ZoomDistance'></a>
***
### Controller3Dd.ZoomDistance Property
Get or set zoom distance 
```csharp
public double ZoomDistance { get; set; }
```
##### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
***
# Methods
<a name='GLOFC_Controller_Controller3Dd_ChangePerspectiveMode(bool)'></a>
***
### Controller3Dd.ChangePerspectiveMode(bool) Method
Set Perpective mode (true) or Othographic mode (false) 
```csharp
public void ChangePerspectiveMode(bool on);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_ChangePerspectiveMode(bool)_on'></a>
`on` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)'></a>
***
### Controller3Dd.HandleKeyboardSlews(bool, Action&lt;KeyboardMonitor&gt;) Method
Owner should call this at regular intervals.  
Handle keyboard, handle other keys if required  
Does not call any GL functions - only affects Matrixcalc  
```csharp
public void HandleKeyboardSlews(bool activated, System.Action<GLOFC.Controller.KeyboardMonitor> handleotherkeys=null);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_activated'></a>
`activated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlews(bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_handleotherkeys'></a>
`handleotherkeys` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__double_double)'></a>
***
### Controller3Dd.HandleKeyboardSlewsAndInvalidateIfMoved(bool, Action&lt;KeyboardMonitor&gt;, double, double) Method
Owner should call this at regular intervals.  
Handle keyboard, handle other keys if required, and invalidates if moved.  
Does not call any GL functions - only affects Matrixcalc  
```csharp
public bool HandleKeyboardSlewsAndInvalidateIfMoved(bool activated, System.Action<GLOFC.Controller.KeyboardMonitor> handleotherkeys=null, double minmove=0.0099999997764825821, double mincamera=1.0);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__double_double)_activated'></a>
`activated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__double_double)_handleotherkeys'></a>
`handleotherkeys` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__double_double)_minmove'></a>
`minmove` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_Controller3Dd_HandleKeyboardSlewsAndInvalidateIfMoved(bool_System_Action_GLOFC_Controller_KeyboardMonitor__double_double)_mincamera'></a>
`mincamera` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_MoveLookAt(OpenTK_Vector3d_bool)'></a>
***
### Controller3Dd.MoveLookAt(Vector3d, bool) Method
Move the look at position, eye position tracks to it
```csharp
public void MoveLookAt(OpenTK.Vector3d pos, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_MoveLookAt(OpenTK_Vector3d_bool)_pos'></a>
`pos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_MoveLookAt(OpenTK_Vector3d_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3Dd_Pan(OpenTK_Vector2d_float)'></a>
***
### Controller3Dd.Pan(Vector2d, float) Method
Pan to this camera position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void Pan(OpenTK.Vector2d pos, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_Pan(OpenTK_Vector2d_float)_pos'></a>
`pos` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_Controller_Controller3Dd_Pan(OpenTK_Vector2d_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_PanTo(OpenTK_Vector3d_float)'></a>
***
### Controller3Dd.PanTo(Vector3d, float) Method
Pan to look at this position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void PanTo(OpenTK.Vector3d normtarget, float timeslewsec=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_PanTo(OpenTK_Vector3d_float)_normtarget'></a>
`normtarget` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_PanTo(OpenTK_Vector3d_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_PanZoomTo(OpenTK_Vector3d_float_float)'></a>
***
### Controller3Dd.PanZoomTo(Vector3d, float, float) Method
Pan and zoom to look at this position. timeslewsec is 0 for immediate, less than 0 estimate, greater than 0 seconds 
```csharp
public void PanZoomTo(OpenTK.Vector3d normtarget, float zoom, float time=0f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_PanZoomTo(OpenTK_Vector3d_float_float)_normtarget'></a>
`normtarget` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_PanZoomTo(OpenTK_Vector3d_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_PanZoomTo(OpenTK_Vector3d_float_float)_time'></a>
`time` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_RecalcMatrices()'></a>
***
### Controller3Dd.RecalcMatrices() Method
Recalculate matrix - only use if changed a fundamental in matrixcalc 
```csharp
public void RecalcMatrices();
```
  
<a name='GLOFC_Controller_Controller3Dd_RecalcMatrixIfMoved(double_double)'></a>
***
### Controller3Dd.RecalcMatrixIfMoved(double, double) Method
Recalc matrix if moved 
```csharp
public bool RecalcMatrixIfMoved(double minmove=0.0099999997764825821, double mincamera=1.0);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_RecalcMatrixIfMoved(double_double)_minmove'></a>
`minmove` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='GLOFC_Controller_Controller3Dd_RecalcMatrixIfMoved(double_double)_mincamera'></a>
`mincamera` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_Redraw()'></a>
***
### Controller3Dd.Redraw() Method
Redraw scene 
```csharp
public void Redraw();
```
  
<a name='GLOFC_Controller_Controller3Dd_Redraw(int)'></a>
***
### Controller3Dd.Redraw(int) Method
Debug only - redraw these number of times and return time in ms
```csharp
public long Redraw(int times);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_Redraw(int)_times'></a>
`times` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_Controller_Controller3Dd_SetCameraDir(OpenTK_Vector2d)'></a>
***
### Controller3Dd.SetCameraDir(Vector2d) Method
Set the camera direction 
```csharp
public void SetCameraDir(OpenTK.Vector2d pos);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_SetCameraDir(OpenTK_Vector2d)_pos'></a>
`pos` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
  
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_float)'></a>
***
### Controller3Dd.SetPositionCamera(Vector3d, Vector3d, float) Method
Set the position, lookat, eyepos, camerarotation 
```csharp
public void SetPositionCamera(OpenTK.Vector3d lookat, OpenTK.Vector3d eyepos, float camerarot);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_float)_lookat'></a>
`lookat` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_float)_eyepos'></a>
`eyepos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(OpenTK_Vector3d_OpenTK_Vector3d_float)_camerarot'></a>
`camerarot` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(string)'></a>
***
### Controller3Dd.SetPositionCamera(string) Method
Set position camera (lookat and eye) from this setting string
```csharp
public bool SetPositionCamera(string s);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_SetPositionCamera(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPosition(OpenTK_Vector3d_float_float)'></a>
***
### Controller3Dd.SlewToPosition(Vector3d, float, float) Method
Slew to lookat position. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void SlewToPosition(OpenTK.Vector3d normpos, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_SlewToPosition(OpenTK_Vector3d_float_float)_normpos'></a>
`normpos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPosition(OpenTK_Vector3d_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPosition(OpenTK_Vector3d_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPositionZoom(OpenTK_Vector3d_float_float_float)'></a>
***
### Controller3Dd.SlewToPositionZoom(Vector3d, float, float, float) Method
Slew to lookat position and zoom. Timeslewsec is 0 for immediate, less than 0 for automatic calc, else seconds. unitspersecond determines speed for automatic 
```csharp
public void SlewToPositionZoom(OpenTK.Vector3d normpos, float zoom, float timeslewsec=0f, float unitspersecond=10000f);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_SlewToPositionZoom(OpenTK_Vector3d_float_float_float)_normpos'></a>
`normpos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPositionZoom(OpenTK_Vector3d_float_float_float)_zoom'></a>
`zoom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPositionZoom(OpenTK_Vector3d_float_float_float)_timeslewsec'></a>
`timeslewsec` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_SlewToPositionZoom(OpenTK_Vector3d_float_float_float)_unitspersecond'></a>
`unitspersecond` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)'></a>
***
### Controller3Dd.Start(GLMatrixCalc, PositionCamerad, GLWindowControl, Vector3d, Vector3d, float) Method
Start the class with this matrixcalc and position camera. Pass the GL window control, and the initial lookat/cameradirection and zoom 
```csharp
public void Start(GLOFC.GLMatrixCalc mc, GLOFC.Controller.PositionCamerad pc, GLOFC.GLWindowControl win, OpenTK.Vector3d lookat, OpenTK.Vector3d cameradirdegrees, float zoomn);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_mc'></a>
`mc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_pc'></a>
`pc` [PositionCamerad](Controller.PositionCamerad 'GLOFC.Controller.PositionCamerad')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_lookat'></a>
`lookat` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_Controller_PositionCamerad_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)'></a>
***
### Controller3Dd.Start(GLMatrixCalc, GLWindowControl, Vector3d, Vector3d, float, bool, bool) Method
Start the class with this matrixcalc. Pass the GL window control, and the initial lookat/cameradirection and zoom.  
           Control if registration of mouse and keyboard UI is performed with GL window control  
           
```csharp
public void Start(GLOFC.GLMatrixCalc mc, GLOFC.GLWindowControl win, OpenTK.Vector3d lookat, OpenTK.Vector3d cameradirdegrees, float zoomn, bool registermouseui=true, bool registerkeyui=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_mc'></a>
`mc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_lookat'></a>
`lookat` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_registermouseui'></a>
`registermouseui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLMatrixCalc_GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_registerkeyui'></a>
`registerkeyui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)'></a>
***
### Controller3Dd.Start(GLWindowControl, Vector3d, Vector3d, float, bool, bool) Method
Start the class. Pass the GL window control, and the initial lookat/cameradirection and zoom.  
           Control if registration of mouse and keyboard UI is performed with GL window control  
           
```csharp
public void Start(GLOFC.GLWindowControl win, OpenTK.Vector3d lookat, OpenTK.Vector3d cameradirdegrees, float zoomn, bool registermouseui=true, bool registerkeyui=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_lookat'></a>
`lookat` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_cameradirdegrees'></a>
`cameradirdegrees` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_zoomn'></a>
`zoomn` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_registermouseui'></a>
`registermouseui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3Dd_Start(GLOFC_GLWindowControl_OpenTK_Vector3d_OpenTK_Vector3d_float_bool_bool)_registerkeyui'></a>
`registerkeyui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3Dd_TranslatePosition(OpenTK_Vector3d_bool)'></a>
***
### Controller3Dd.TranslatePosition(Vector3d, bool) Method
Translate the eye and look. 
```csharp
public void TranslatePosition(OpenTK.Vector3d posx, bool killslew=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3Dd_TranslatePosition(OpenTK_Vector3d_bool)_posx'></a>
`posx` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_Controller_Controller3Dd_TranslatePosition(OpenTK_Vector3d_bool)_killslew'></a>
`killslew` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
