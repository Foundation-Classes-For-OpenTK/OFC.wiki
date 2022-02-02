##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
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
  
<a name='GLOFC_Controller_Controller3DBase_KeyDown(object_GLOFC_GLKeyEventArgs)'></a>
***
### Controller3DBase.KeyDown(object, GLKeyEventArgs) Method
Key Down handler - hook to GLWindowControl 
```csharp
public void KeyDown(object sender, GLOFC.GLKeyEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_KeyDown(object_GLOFC_GLKeyEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_KeyDown(object_GLOFC_GLKeyEventArgs)_e'></a>
`e` [GLKeyEventArgs](GLKeyEventArgs 'GLOFC.GLKeyEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_KeyUp(object_GLOFC_GLKeyEventArgs)'></a>
***
### Controller3DBase.KeyUp(object, GLKeyEventArgs) Method
Key Up handler - hook to GLWindowControl
```csharp
public void KeyUp(object sender, GLOFC.GLKeyEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_KeyUp(object_GLOFC_GLKeyEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_KeyUp(object_GLOFC_GLKeyEventArgs)_e'></a>
`e` [GLKeyEventArgs](GLKeyEventArgs 'GLOFC.GLKeyEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseDown(object_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseDown(object, GLMouseEventArgs) Method
Mouse Down handler - hook to GLWindowControl 
```csharp
public void MouseDown(object sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseDown(object_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseDown(object_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseMove(object_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseMove(object, GLMouseEventArgs) Method
Mouse Move handler - hook to GLWindowControl
```csharp
public void MouseMove(object sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseMove(object_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseMove(object_GLOFC_GLMouseEventArgs)_e'></a>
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
  
<a name='GLOFC_Controller_Controller3DBase_MouseUp(object_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseUp(object, GLMouseEventArgs) Method
Mouse Up handler - hook to GLWindowControl
```csharp
public void MouseUp(object sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseUp(object_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseUp(object_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(object_GLOFC_GLMouseEventArgs)'></a>
***
### Controller3DBase.MouseWheel(object, GLMouseEventArgs) Method
Mouse Wheel handler - hook to GLWindowControl
```csharp
public void MouseWheel(object sender, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(object_GLOFC_GLMouseEventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_Controller_Controller3DBase_MouseWheel(object_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
