##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLControlDisplay Class
Control display implements a GLWindowControl interface to hook to GLWinFormControl  
And implements the top level control which holds all other controls as children.  
```csharp
public class GLControlDisplay : GLOFC.GL4.Controls.GLBaseControl,
GLOFC.GLWindowControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLControlDisplay  

Implements [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)'></a>
***
### GLControlDisplay.GLControlDisplay(GLItemsList, GLWindowControl, GLMatrixCalc, bool, float, float, int) Constructor
Construct a control display  
```csharp
public GLControlDisplay(GLOFC.GL4.GLItemsList items, GLOFC.GLWindowControl win, GLOFC.GLMatrixCalc mc, bool depthtest=true, float startz=0.001f, float deltaz=0.001f, int arbbufferid=10);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_items'></a>
`items` [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
Items to store GL data to
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_win'></a>
`win` [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl')  
GLWindowControl to hook to
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_mc'></a>
`mc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
Matrix Calc to use
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_depthtest'></a>
`depthtest` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Enable depth test
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_startz'></a>
`startz` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Start Z for nearest top level window
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_deltaz'></a>
`deltaz` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Delta Z between each top level window
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLControlDisplay(GLOFC_GL4_GLItemsList_GLOFC_GLWindowControl_GLOFC_GLMatrixCalc_bool_float_float_int)_arbbufferid'></a>
`arbbufferid` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
ARB buffer to use for texture bindless storage
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLControlDisplay_ElapsedTimems'></a>
***
### GLControlDisplay.ElapsedTimems Property
Get elapsed time in ms 
```csharp
public ulong ElapsedTimems { get; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')

Implements [ElapsedTimems](GLWindowControl#GLOFC.GLWindowControl.ElapsedTimems 'GLOFC.GLWindowControl.ElapsedTimems')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Focused'></a>
***
### GLControlDisplay.Focused Property
Is the control display gl window focused? 
```csharp
public override bool Focused { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Focused](GLWindowControl#GLOFC.GLWindowControl.Focused 'GLOFC.GLWindowControl.Focused')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_GLWindowControlScreenRectangle'></a>
***
### GLControlDisplay.GLWindowControlScreenRectangle Property
Get screen rectangle of gl window 
```csharp
public System.Drawing.Rectangle GLWindowControlScreenRectangle { get; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')

Implements [GLWindowControlScreenRectangle](GLWindowControl#GLOFC.GLWindowControl.GLWindowControlScreenRectangle 'GLOFC.GLWindowControl.GLWindowControlScreenRectangle')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_MatrixCalc'></a>
***
### GLControlDisplay.MatrixCalc Property
Matrix Calc for the system 
```csharp
public GLOFC.GLMatrixCalc MatrixCalc { get; set; }
```
##### Property Value
[GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_MousePosition'></a>
***
### GLControlDisplay.MousePosition Property
Get mouse position in gl window 
```csharp
public System.Drawing.Point MousePosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MousePosition](GLWindowControl#GLOFC.GLWindowControl.MousePosition 'GLOFC.GLWindowControl.MousePosition')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_MouseWindowPosition'></a>
***
### GLControlDisplay.MouseWindowPosition Property
Get mouse screen position taking into consideration the viewport/scaling etc
```csharp
public System.Drawing.Point MouseWindowPosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MouseWindowPosition](GLWindowControl#GLOFC.GLWindowControl.MouseWindowPosition 'GLOFC.GLWindowControl.MouseWindowPosition')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Paint'></a>
***
### GLControlDisplay.Paint Property
Paint call back. ulong is elapsed time in ms 
```csharp
public System.Action<object,ulong> Paint { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [Paint](GLWindowControl#GLOFC.GLWindowControl.Paint 'GLOFC.GLWindowControl.Paint')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_RequestRender'></a>
***
### GLControlDisplay.RequestRender Property
Request a render.  Set whenever anything is invalidated by a control.
```csharp
public bool RequestRender { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLControlDisplay_Add(GLOFC_GL4_Controls_GLBaseControl_bool)'></a>
***
### GLControlDisplay.Add(GLBaseControl, bool) Method
Attach control as child of control  
```csharp
public override void Add(GLOFC.GL4.Controls.GLBaseControl child, bool atback=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Child control
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_atback'></a>
`atback` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
False, at front of Z order, True, at back
  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Animate(ulong)'></a>
***
### GLControlDisplay.Animate(ulong) Method
Call during system tick to perform window animation  
```csharp
public void Animate(ulong ts);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_Animate(ulong)_ts'></a>
`ts` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Timestamp, obtained from window control
  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_BringToFront(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLControlDisplay.BringToFront(GLBaseControl) Method
Bring child to the front of its parent Z order. True if already at front. 
```csharp
public override bool BringToFront(GLOFC.GL4.Controls.GLBaseControl other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_BringToFront(GLOFC_GL4_Controls_GLBaseControl)_other'></a>
`other` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_EnsureCurrentContext()'></a>
***
### GLControlDisplay.EnsureCurrentContext() Method
Ensure this is the current context 
```csharp
public void EnsureCurrentContext();
```

Implements [EnsureCurrentContext()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.EnsureCurrentContext() 'GLOFC.GLWindowControl.EnsureCurrentContext()')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Invalidate()'></a>
***
### GLControlDisplay.Invalidate() Method
Invalidate the window 
```csharp
public override void Invalidate();
```

Implements [Invalidate()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.Invalidate() 'GLOFC.GLWindowControl.Invalidate()')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_IsCurrent()'></a>
***
### GLControlDisplay.IsCurrent() Method
Is context current to opengl 
```csharp
public bool IsCurrent();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  

Implements [IsCurrent()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.IsCurrent() 'GLOFC.GLWindowControl.IsCurrent()')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Layout(System_Drawing_Rectangle)'></a>
***
### GLControlDisplay.Layout(Rectangle) Method
Do not use on control display 
```csharp
public override void Layout(ref System.Drawing.Rectangle parentarea);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_Layout(System_Drawing_Rectangle)_parentarea'></a>
`parentarea` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Render(GLOFC_GL4_GLRenderState_ulong)'></a>
***
### GLControlDisplay.Render(GLRenderState, ulong) Method
Called by an override to GLWinFormControl Paint or other to render the controls  
```csharp
public void Render(GLOFC.GL4.GLRenderState currentstate, ulong ts);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_Render(GLOFC_GL4_GLRenderState_ulong)_currentstate'></a>
`currentstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
Render state
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_Render(GLOFC_GL4_GLRenderState_ulong)_ts'></a>
`ts` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Time stamp from Paint
  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_ReRender()'></a>
***
### GLControlDisplay.ReRender() Method
Request a render.  Set whenever anything is invalidated by a control.
```csharp
public void ReRender();
```
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_ResumeLayout()'></a>
***
### GLControlDisplay.ResumeLayout() Method
Do not use on control display 
```csharp
public void ResumeLayout();
```
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetCursor(GLOFC_GLWindowControl_GLCursorType)'></a>
***
### GLControlDisplay.SetCursor(GLCursorType) Method
Internal interface do not use 
```csharp
public void SetCursor(GLOFC.GLWindowControl.GLCursorType t);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetCursor(GLOFC_GLWindowControl_GLCursorType)_t'></a>
`t` [GLCursorType](GLWindowControl#GLOFC.GLWindowControl.GLCursorType 'GLOFC.GLWindowControl.GLCursorType')  
  

Implements [SetCursor(GLCursorType)](GLOFC.GLWindowControl#GLOFC.GLWindowControl.SetCursor(GLOFC.GLWindowControl.GLCursorType) 'GLOFC.GLWindowControl.SetCursor(GLOFC.GLWindowControl.GLCursorType)')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetPos(int_int_int_int)'></a>
***
### GLControlDisplay.SetPos(int, int, int, int) Method
Do not use on control display 
```csharp
protected override void SetPos(int left, int top, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetPos(int_int_int_int)_left'></a>
`left` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetPos(int_int_int_int)_top'></a>
`top` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetPos(int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SetPos(int_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLControlDisplay_SuspendLayout()'></a>
***
### GLControlDisplay.SuspendLayout() Method
Do not use on control display 
```csharp
public void SuspendLayout();
```
  
