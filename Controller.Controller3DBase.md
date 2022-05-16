##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](Class-List#GLOFC.Controller 'GLOFC.Controller')
***
### Controller3DBase Class
Base class for 3dControllers - handles mouse and keyboard   
```csharp
public abstract class Controller3DBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Controller3DBase  

Derived  
&#8627; [Controller3D](Controller.Controller3D 'GLOFC.Controller.Controller3D')  
&#8627; [Controller3Dd](Controller.Controller3Dd 'GLOFC.Controller.Controller3Dd')  
***
# Fields
<a name='GLOFC_Controller_Controller3DBase_KeyboardRotateSpeed'></a>
***
### Controller3DBase.KeyboardRotateSpeed Field
Optional set to scale camera key rotation commands given this time interval
```csharp
public Func<int,float> KeyboardRotateSpeed;
```
##### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='GLOFC_Controller_Controller3DBase_KeyboardTravelSpeed'></a>
***
### Controller3DBase.KeyboardTravelSpeed Field
Optional set to scale travel key commands given this time interval and camera distance 
```csharp
public Func<int,float,float> KeyboardTravelSpeed;
```
##### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')
  
<a name='GLOFC_Controller_Controller3DBase_KeyboardZoomSpeed'></a>
***
### Controller3DBase.KeyboardZoomSpeed Field
Optional set to scale zoom speed commands given this time interval
```csharp
public Func<int,float> KeyboardZoomSpeed;
```
##### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
***
# Properties
<a name='GLOFC_Controller_Controller3DBase_MatrixCalc'></a>
***
### Controller3DBase.MatrixCalc Property
Matrix Calc to use 
```csharp
public GLOFC.GLMatrixCalc MatrixCalc { get; set; }
```
##### Property Value
[GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')
  
<a name='GLOFC_Controller_Controller3DBase_MouseRotateAmountPerPixel'></a>
***
### Controller3DBase.MouseRotateAmountPerPixel Property
Amount to rotate per pixel for mouse 
```csharp
public float MouseRotateAmountPerPixel { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_Controller3DBase_MouseTranslateAmountAtZoom1PerPixel'></a>
***
### Controller3DBase.MouseTranslateAmountAtZoom1PerPixel Property
Amount to translate per pixel (at zoom 1) for mouse 
```csharp
public float MouseTranslateAmountAtZoom1PerPixel { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_Controller3DBase_MouseUpDownAmountAtZoom1PerPixel'></a>
***
### Controller3DBase.MouseUpDownAmountAtZoom1PerPixel Property
Amount to move up/down per pixel (at zoom 1) for mouse
```csharp
public float MouseUpDownAmountAtZoom1PerPixel { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_Controller_Controller3DBase_YHoldMovement'></a>
***
### Controller3DBase.YHoldMovement Property
Set for Y Hold movement 
```csharp
public bool YHoldMovement { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_Controller_Controller3DBase_HandleKeyboardSlews(ulong_bool_bool_System_Action_GLOFC_Controller_KeyboardMonitor_)'></a>
***
### Controller3DBase.HandleKeyboardSlews(ulong, bool, bool, Action&lt;KeyboardMonitor&gt;) Method
Handle keyboard, handle other keys if required. Note does not call any GL functions   
```csharp
protected int HandleKeyboardSlews(ulong curtime, bool focused, bool activated, System.Action<GLOFC.Controller.KeyboardMonitor> handleotherkeys=null);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_HandleKeyboardSlews(ulong_bool_bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_curtime'></a>
`curtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
  
<a name='GLOFC_Controller_Controller3DBase_HandleKeyboardSlews(ulong_bool_bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_focused'></a>
`focused` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3DBase_HandleKeyboardSlews(ulong_bool_bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_activated'></a>
`activated` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3DBase_HandleKeyboardSlews(ulong_bool_bool_System_Action_GLOFC_Controller_KeyboardMonitor_)_handleotherkeys'></a>
`handleotherkeys` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLWindowControl)'></a>
***
### Controller3DBase.Hook(GLBaseControl, GLWindowControl) Method
Hook a GL base control to our handlers 
```csharp
public void Hook(GLOFC.GL4.Controls.GLBaseControl c, GLOFC.GLWindowControl wc);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLWindowControl)_c'></a>
`c` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLWindowControl)_wc'></a>
`wc` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
  
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GLWindowControl_bool_bool)'></a>
***
### Controller3DBase.Hook(GLWindowControl, bool, bool) Method
Hook glwindow control to our handlers 
```csharp
public void Hook(GLOFC.GLWindowControl win, bool registermouseui=true, bool registerkeyui=true);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GLWindowControl_bool_bool)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GLWindowControl_bool_bool)_registermouseui'></a>
`registermouseui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_Controller3DBase_Hook(GLOFC_GLWindowControl_bool_bool)_registerkeyui'></a>
`registerkeyui` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_Controller_Controller3DBase_KeyDown(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)'></a>
***
### Controller3DBase.KeyDown(GLWindowControl, GLKeyEventArgs) Method
Key Down handler - hook to GLWindowControl 
```csharp
public void KeyDown(GLOFC.GLWindowControl sender, GLOFC.GLKeyEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_KeyDown(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_KeyDown(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)_e'></a>
`e` [GLKeyEventArgs](GLKeyEventArgs 'GLOFC.GLKeyEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_KeyUp(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)'></a>
***
### Controller3DBase.KeyUp(GLWindowControl, GLKeyEventArgs) Method
Key Up handler - hook to GLWindowControl
```csharp
public void KeyUp(GLOFC.GLWindowControl sender, GLOFC.GLKeyEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_KeyUp(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_KeyUp(GLOFC_GLWindowControl_GLOFC_GLKeyEventArgs)_e'></a>
`e` [GLKeyEventArgs](GLKeyEventArgs 'GLOFC.GLKeyEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseDown(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseDown(GLWindowControl, GLMouseEventArgs) Method
Mouse Down handler - hook to GLWindowControl 
```csharp
public void MouseDown(GLOFC.GLWindowControl sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseDown(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseDown(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseMove(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseMove(GLWindowControl, GLMouseEventArgs) Method
Mouse Move handler - hook to GLWindowControl
```csharp
public void MouseMove(GLOFC.GLWindowControl sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseMove(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseMove(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseMovedSq(GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseMovedSq(GLMouseEventArgs) Method
How much has the mouse moved since mouse down? 
```csharp
public int MouseMovedSq(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseMovedSq(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseUp(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseUp(GLWindowControl, GLMouseEventArgs) Method
Mouse Up handler - hook to GLWindowControl
```csharp
public void MouseUp(GLOFC.GLWindowControl sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseUp(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseUp(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseWheel(GLWindowControl, GLMouseEventArgs) Method
Mouse Wheel handler - hook to GLWindowControl
```csharp
public void MouseWheel(GLOFC.GLWindowControl sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(GLOFC_GLWindowControl_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
