##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.WinForm](Class-List#GLOFC.WinForm 'GLOFC.WinForm')
***
### GLWinFormControl Class
A win form control version of GLWindowControl  
Runs a GLControl from OpenTK, and vectors the GLControl events thru the GLWindowControl standard event interfaces.  
Events from GLControl are translated into GLWindowControl events for dispatch.  
```csharp
public class GLWinFormControl :
GLOFC.GLWindowControl,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLWinFormControl  

Implements [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)'></a>
***
### GLWinFormControl.GLWinFormControl(Control, GraphicsMode, int, int, GraphicsContextFlags) Constructor
Make a GL Control and attach to control.  
```csharp
public GLWinFormControl(System.Windows.Forms.Control attachcontrol, OpenTK.Graphics.GraphicsMode mode=null, int major=1, int minor=0, OpenTK.Graphics.GraphicsContextFlags flags=OpenTK.Graphics.GraphicsContextFlags.Default);
```
##### Parameters
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_attachcontrol'></a>
`attachcontrol` [System.Windows.Forms.Control](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Control 'System.Windows.Forms.Control')  
Control to attach the GL Control to
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_mode'></a>
`mode` [OpenTK.Graphics.GraphicsMode](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.GraphicsMode 'OpenTK.Graphics.GraphicsMode')  
TK graphics mode. If null, GraphicsMode.Default is used
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_major'></a>
`major` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Major GL mode (default 1. 1.0 asks for the latest version compatible with 1.0)
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_minor'></a>
`minor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Minor GL mode (default 0)
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_flags'></a>
`flags` [OpenTK.Graphics.GraphicsContextFlags](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.GraphicsContextFlags 'OpenTK.Graphics.GraphicsContextFlags')  
Graphic context flags, default is Default
  
  
***
# Properties
<a name='GLOFC_WinForm_GLWinFormControl_BackColor'></a>
***
### GLWinFormControl.BackColor Property
Back Color
```csharp
public System.Drawing.Color BackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_WinForm_GLWinFormControl_ClearBuffers'></a>
***
### GLWinFormControl.ClearBuffers Property
What buffer to clear each time 
```csharp
public OpenTK.Graphics.OpenGL.ClearBufferMask ClearBuffers { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL.ClearBufferMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClear.xml 'OpenTK.Graphics.OpenGL.ClearBufferMask')
  
<a name='GLOFC_WinForm_GLWinFormControl_ElapsedTimems'></a>
***
### GLWinFormControl.ElapsedTimems Property
Current elapsed time in milliseconds 
```csharp
public ulong ElapsedTimems { get; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')

Implements [ElapsedTimems](GLWindowControl#GLOFC.GLWindowControl.ElapsedTimems 'GLOFC.GLWindowControl.ElapsedTimems')  
  
<a name='GLOFC_WinForm_GLWinFormControl_EnsureCurrent'></a>
***
### GLWinFormControl.EnsureCurrent Property
Set to make it ensure current when mouse/key/paint is called 
```csharp
public bool EnsureCurrent { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_WinForm_GLWinFormControl_Focused'></a>
***
### GLWinFormControl.Focused Property
Is Focused 
```csharp
public bool Focused { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Focused](GLWindowControl#GLOFC.GLWindowControl.Focused 'GLOFC.GLWindowControl.Focused')  
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWindowControlScreenRectangle'></a>
***
### GLWinFormControl.GLWindowControlScreenRectangle Property
Get screen rectangle of gl window 
```csharp
public System.Drawing.Rectangle GLWindowControlScreenRectangle { get; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')

Implements [GLWindowControlScreenRectangle](GLWindowControl#GLOFC.GLWindowControl.GLWindowControlScreenRectangle 'GLOFC.GLWindowControl.GLWindowControlScreenRectangle')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Height'></a>
***
### GLWinFormControl.Height Property
Screen height
```csharp
public int Height { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Height](GLWindowControl#GLOFC.GLWindowControl.Height 'GLOFC.GLWindowControl.Height')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyDown'></a>
***
### GLWinFormControl.KeyDown Property
Key down call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyDown](GLWindowControl#GLOFC.GLWindowControl.KeyDown 'GLOFC.GLWindowControl.KeyDown')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyPress'></a>
***
### GLWinFormControl.KeyPress Property
Key press call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyPress { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyPress](GLWindowControl#GLOFC.GLWindowControl.KeyPress 'GLOFC.GLWindowControl.KeyPress')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyUp'></a>
***
### GLWinFormControl.KeyUp Property
Key up call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyUp](GLWindowControl#GLOFC.GLWindowControl.KeyUp 'GLOFC.GLWindowControl.KeyUp')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseClick'></a>
***
### GLWinFormControl.MouseClick Property
Mouse click call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseClick](GLWindowControl#GLOFC.GLWindowControl.MouseClick 'GLOFC.GLWindowControl.MouseClick')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseDoubleClick'></a>
***
### GLWinFormControl.MouseDoubleClick Property
Mouse double click call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseDoubleClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseDoubleClick](GLWindowControl#GLOFC.GLWindowControl.MouseDoubleClick 'GLOFC.GLWindowControl.MouseDoubleClick')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseDown'></a>
***
### GLWinFormControl.MouseDown Property
Mouse down call back 
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseDown](GLWindowControl#GLOFC.GLWindowControl.MouseDown 'GLOFC.GLWindowControl.MouseDown')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseEnter'></a>
***
### GLWinFormControl.MouseEnter Property
Mouse enter call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseEnter { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseEnter](GLWindowControl#GLOFC.GLWindowControl.MouseEnter 'GLOFC.GLWindowControl.MouseEnter')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseLeave'></a>
***
### GLWinFormControl.MouseLeave Property
Mouse leave call back 
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseLeave { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseLeave](GLWindowControl#GLOFC.GLWindowControl.MouseLeave 'GLOFC.GLWindowControl.MouseLeave')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseMove'></a>
***
### GLWinFormControl.MouseMove Property
Mouse move call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseMove { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseMove](GLWindowControl#GLOFC.GLWindowControl.MouseMove 'GLOFC.GLWindowControl.MouseMove')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MousePosition'></a>
***
### GLWinFormControl.MousePosition Property
Get mouse position in gl window 
```csharp
public System.Drawing.Point MousePosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MousePosition](GLWindowControl#GLOFC.GLWindowControl.MousePosition 'GLOFC.GLWindowControl.MousePosition')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseUp'></a>
***
### GLWinFormControl.MouseUp Property
Mouse up call back 
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseUp](GLWindowControl#GLOFC.GLWindowControl.MouseUp 'GLOFC.GLWindowControl.MouseUp')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseWheel'></a>
***
### GLWinFormControl.MouseWheel Property
Mouse wheel call back
```csharp
public System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseWheel { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseWheel](GLWindowControl#GLOFC.GLWindowControl.MouseWheel 'GLOFC.GLWindowControl.MouseWheel')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseWindowPosition'></a>
***
### GLWinFormControl.MouseWindowPosition Property
Get mouse screen position taking into consideration the viewport/scaling etc
```csharp
public System.Drawing.Point MouseWindowPosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MouseWindowPosition](GLWindowControl#GLOFC.GLWindowControl.MouseWindowPosition 'GLOFC.GLWindowControl.MouseWindowPosition')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Paint'></a>
***
### GLWinFormControl.Paint Property
Paint call back. ulong is elapsed time in ms 
```csharp
public System.Action<ulong> Paint { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [Paint](GLWindowControl#GLOFC.GLWindowControl.Paint 'GLOFC.GLWindowControl.Paint')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Profile'></a>
***
### GLWinFormControl.Profile Property
GL profile 
```csharp
public GLOFC.GLWindowControl.GLProfile Profile { get; }
```
##### Property Value
[GLProfile](GLWindowControl#GLOFC.GLWindowControl.GLProfile 'GLOFC.GLWindowControl.GLProfile')

Implements [Profile](GLWindowControl#GLOFC.GLWindowControl.Profile 'GLOFC.GLWindowControl.Profile')  
  
<a name='GLOFC_WinForm_GLWinFormControl_RenderState'></a>
***
### GLWinFormControl.RenderState Property
Screen rectangle 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')
  
<a name='GLOFC_WinForm_GLWinFormControl_Resize'></a>
***
### GLWinFormControl.Resize Property
Resize call back 
```csharp
public System.Action<GLOFC.GLWindowControl> Resize { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [Resize](GLWindowControl#GLOFC.GLWindowControl.Resize 'GLOFC.GLWindowControl.Resize')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Size'></a>
***
### GLWinFormControl.Size Property
Screen size
```csharp
public System.Drawing.Size Size { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')

Implements [Size](GLWindowControl#GLOFC.GLWindowControl.Size 'GLOFC.GLWindowControl.Size')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Width'></a>
***
### GLWinFormControl.Width Property
Screen width 
```csharp
public int Width { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Width](GLWindowControl#GLOFC.GLWindowControl.Width 'GLOFC.GLWindowControl.Width')  
  
***
# Methods
<a name='GLOFC_WinForm_GLWinFormControl_Dispose()'></a>
***
### GLWinFormControl.Dispose() Method
Close down 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_WinForm_GLWinFormControl_EnsureCurrentContext()'></a>
***
### GLWinFormControl.EnsureCurrentContext() Method
Ensure this context is current 
```csharp
public void EnsureCurrentContext();
```

Implements [EnsureCurrentContext()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.EnsureCurrentContext() 'GLOFC.GLWindowControl.EnsureCurrentContext()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Invalidate()'></a>
***
### GLWinFormControl.Invalidate() Method
Invalidate and redraw 
```csharp
public void Invalidate();
```

Implements [Invalidate()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.Invalidate() 'GLOFC.GLWindowControl.Invalidate()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_IsCurrent()'></a>
***
### GLWinFormControl.IsCurrent() Method
Is GL context ours? 
```csharp
public bool IsCurrent();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  

Implements [IsCurrent()](GLOFC.GLWindowControl#GLOFC.GLWindowControl.IsCurrent() 'GLOFC.GLWindowControl.IsCurrent()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)'></a>
***
### GLWinFormControl.SetCursor(GLCursorType) Method
Set cursor type 
```csharp
public void SetCursor(GLOFC.GLWindowControl.GLCursorType t);
```
##### Parameters
<a name='GLOFC_WinForm_GLWinFormControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)_t'></a>
`t` [GLCursorType](GLWindowControl#GLOFC.GLWindowControl.GLCursorType 'GLOFC.GLWindowControl.GLCursorType')  
  

Implements [SetCursor(GLCursorType)](GLOFC.GLWindowControl#GLOFC.GLWindowControl.SetCursor(GLOFC.GLWindowControl.GLCursorType) 'GLOFC.GLWindowControl.SetCursor(GLOFC.GLWindowControl.GLCursorType)')  
  
