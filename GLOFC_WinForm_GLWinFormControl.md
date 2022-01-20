#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.WinForm](GLOFC-Class-List#GLOFC_WinForm 'GLOFC.WinForm')
## GLWinFormControl Class
A win form control version of GLWindowControl  
Runs a GLControl from OpenTK, and vectors the GLControl events thru the GLWindowControl standard event interfaces.  
Events from GLControl are translated into GLWindowControl events for dispatch.  
```csharp
public class GLWinFormControl :
GLOFC.GLWindowControl,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLWinFormControl  

Implements [GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Constructors
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode)'></a>
## GLWinFormControl.GLWinFormControl(Control, GraphicsMode) Constructor
Make a GL Control and attach to control.  
```csharp
public GLWinFormControl(System.Windows.Forms.Control attachcontrol, OpenTK.Graphics.GraphicsMode mode=null);
```
#### Parameters
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode)_attachcontrol'></a>
`attachcontrol` [System.Windows.Forms.Control](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Control 'System.Windows.Forms.Control')  
Control to attach the GL Control to
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWinFormControl(System_Windows_Forms_Control_OpenTK_Graphics_GraphicsMode)_mode'></a>
`mode` [OpenTK.Graphics.GraphicsMode](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.GraphicsMode 'OpenTK.Graphics.GraphicsMode')  
TK graphics mode
  
  
### Properties
<a name='GLOFC_WinForm_GLWinFormControl_BackColor'></a>
## GLWinFormControl.BackColor Property
Back Color
```csharp
public System.Drawing.Color BackColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_WinForm_GLWinFormControl_ClearBuffers'></a>
## GLWinFormControl.ClearBuffers Property
What buffer to clear each time 
```csharp
public OpenTK.Graphics.OpenGL.ClearBufferMask ClearBuffers { get; set; }
```
#### Property Value
[OpenTK.Graphics.OpenGL.ClearBufferMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClear.xml 'OpenTK.Graphics.OpenGL.ClearBufferMask')
  
<a name='GLOFC_WinForm_GLWinFormControl_ElapsedTimems'></a>
## GLWinFormControl.ElapsedTimems Property
Current elapsed time in milliseconds 
```csharp
public ulong ElapsedTimems { get; }
```
#### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')

Implements [ElapsedTimems](GLOFC_GLWindowControl#GLOFC_GLWindowControl_ElapsedTimems 'GLOFC.GLWindowControl.ElapsedTimems')  
  
<a name='GLOFC_WinForm_GLWinFormControl_EnsureCurrent'></a>
## GLWinFormControl.EnsureCurrent Property
Set to make it ensure current when mouse/key/paint is called 
```csharp
public bool EnsureCurrent { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_WinForm_GLWinFormControl_Focused'></a>
## GLWinFormControl.Focused Property
Is Focused 
```csharp
public bool Focused { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Focused](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Focused 'GLOFC.GLWindowControl.Focused')  
  
<a name='GLOFC_WinForm_GLWinFormControl_GLWindowControlScreenRectangle'></a>
## GLWinFormControl.GLWindowControlScreenRectangle Property
Get screen rectangle of gl window 
```csharp
public System.Drawing.Rectangle GLWindowControlScreenRectangle { get; }
```
#### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')

Implements [GLWindowControlScreenRectangle](GLOFC_GLWindowControl#GLOFC_GLWindowControl_GLWindowControlScreenRectangle 'GLOFC.GLWindowControl.GLWindowControlScreenRectangle')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Height'></a>
## GLWinFormControl.Height Property
Screen height
```csharp
public int Height { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Height](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Height 'GLOFC.GLWindowControl.Height')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyDown'></a>
## GLWinFormControl.KeyDown Property
Key down call back
```csharp
public System.Action<object,GLOFC.GLKeyEventArgs> KeyDown { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyDown](GLOFC_GLWindowControl#GLOFC_GLWindowControl_KeyDown 'GLOFC.GLWindowControl.KeyDown')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyPress'></a>
## GLWinFormControl.KeyPress Property
Key press call back
```csharp
public System.Action<object,GLOFC.GLKeyEventArgs> KeyPress { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyPress](GLOFC_GLWindowControl#GLOFC_GLWindowControl_KeyPress 'GLOFC.GLWindowControl.KeyPress')  
  
<a name='GLOFC_WinForm_GLWinFormControl_KeyUp'></a>
## GLWinFormControl.KeyUp Property
Key up call back
```csharp
public System.Action<object,GLOFC.GLKeyEventArgs> KeyUp { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [KeyUp](GLOFC_GLWindowControl#GLOFC_GLWindowControl_KeyUp 'GLOFC.GLWindowControl.KeyUp')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseClick'></a>
## GLWinFormControl.MouseClick Property
Mouse click call back
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseClick { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseClick](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseClick 'GLOFC.GLWindowControl.MouseClick')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseDoubleClick'></a>
## GLWinFormControl.MouseDoubleClick Property
Mouse double click call back
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseDoubleClick { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseDoubleClick](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseDoubleClick 'GLOFC.GLWindowControl.MouseDoubleClick')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseDown'></a>
## GLWinFormControl.MouseDown Property
Mouse down call back 
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseDown { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseDown](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseDown 'GLOFC.GLWindowControl.MouseDown')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseEnter'></a>
## GLWinFormControl.MouseEnter Property
Mouse enter call back
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseEnter { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseEnter](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseEnter 'GLOFC.GLWindowControl.MouseEnter')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseLeave'></a>
## GLWinFormControl.MouseLeave Property
Mouse leave call back 
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseLeave { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseLeave](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseLeave 'GLOFC.GLWindowControl.MouseLeave')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseMove'></a>
## GLWinFormControl.MouseMove Property
Mouse move call back
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseMove { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseMove](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseMove 'GLOFC.GLWindowControl.MouseMove')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MousePosition'></a>
## GLWinFormControl.MousePosition Property
Get mouse position in gl window 
```csharp
public System.Drawing.Point MousePosition { get; }
```
#### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MousePosition](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MousePosition 'GLOFC.GLWindowControl.MousePosition')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseUp'></a>
## GLWinFormControl.MouseUp Property
Mouse up call back 
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseUp { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseUp](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseUp 'GLOFC.GLWindowControl.MouseUp')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseWheel'></a>
## GLWinFormControl.MouseWheel Property
Mouse wheel call back
```csharp
public System.Action<object,GLOFC.GLMouseEventArgs> MouseWheel { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [MouseWheel](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseWheel 'GLOFC.GLWindowControl.MouseWheel')  
  
<a name='GLOFC_WinForm_GLWinFormControl_MouseWindowPosition'></a>
## GLWinFormControl.MouseWindowPosition Property
Get mouse screen position taking into consideration the viewport/scaling etc
```csharp
public System.Drawing.Point MouseWindowPosition { get; }
```
#### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')

Implements [MouseWindowPosition](GLOFC_GLWindowControl#GLOFC_GLWindowControl_MouseWindowPosition 'GLOFC.GLWindowControl.MouseWindowPosition')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Paint'></a>
## GLWinFormControl.Paint Property
Paint call back. ulong is elapsed time in ms 
```csharp
public System.Action<object,ulong> Paint { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [Paint](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Paint 'GLOFC.GLWindowControl.Paint')  
  
<a name='GLOFC_WinForm_GLWinFormControl_RenderState'></a>
## GLWinFormControl.RenderState Property
Screen rectangle 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
#### Property Value
[GLRenderState](GLOFC_GL4_GLRenderState 'GLOFC.GL4.GLRenderState')
  
<a name='GLOFC_WinForm_GLWinFormControl_Resize'></a>
## GLWinFormControl.Resize Property
Resize call back 
```csharp
public System.Action<object> Resize { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [Resize](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Resize 'GLOFC.GLWindowControl.Resize')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Size'></a>
## GLWinFormControl.Size Property
Screen size
```csharp
public System.Drawing.Size Size { get; }
```
#### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')

Implements [Size](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Size 'GLOFC.GLWindowControl.Size')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Width'></a>
## GLWinFormControl.Width Property
Screen width 
```csharp
public int Width { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Width](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Width 'GLOFC.GLWindowControl.Width')  
  
### Methods
<a name='GLOFC_WinForm_GLWinFormControl_Dispose()'></a>
## GLWinFormControl.Dispose() Method
Close down 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_WinForm_GLWinFormControl_EnsureCurrentContext()'></a>
## GLWinFormControl.EnsureCurrentContext() Method
Ensure this context is current 
```csharp
public void EnsureCurrentContext();
```

Implements [EnsureCurrentContext()](GLOFC_GLWindowControl#GLOFC_GLWindowControl_EnsureCurrentContext() 'GLOFC.GLWindowControl.EnsureCurrentContext()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_Invalidate()'></a>
## GLWinFormControl.Invalidate() Method
Invalidate and redraw 
```csharp
public void Invalidate();
```

Implements [Invalidate()](GLOFC_GLWindowControl#GLOFC_GLWindowControl_Invalidate() 'GLOFC.GLWindowControl.Invalidate()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_IsCurrent()'></a>
## GLWinFormControl.IsCurrent() Method
Is GL context ours? 
```csharp
public bool IsCurrent();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  

Implements [IsCurrent()](GLOFC_GLWindowControl#GLOFC_GLWindowControl_IsCurrent() 'GLOFC.GLWindowControl.IsCurrent()')  
  
<a name='GLOFC_WinForm_GLWinFormControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)'></a>
## GLWinFormControl.SetCursor(GLCursorType) Method
Set cursor type 
```csharp
public void SetCursor(GLOFC.GLWindowControl.GLCursorType t);
```
#### Parameters
<a name='GLOFC_WinForm_GLWinFormControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)_t'></a>
`t` [GLCursorType](GLOFC_GLWindowControl#GLOFC_GLWindowControl_GLCursorType 'GLOFC.GLWindowControl.GLCursorType')  
  

Implements [SetCursor(GLCursorType)](GLOFC_GLWindowControl#GLOFC_GLWindowControl_SetCursor(GLOFC_GLWindowControl_GLCursorType) 'GLOFC.GLWindowControl.SetCursor(GLOFC.GLWindowControl.GLCursorType)')  
  
