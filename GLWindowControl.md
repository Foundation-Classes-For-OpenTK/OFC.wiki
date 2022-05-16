##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC](Class-List#GLOFC 'GLOFC')
***
### GLWindowControl Interface
This is the base interface which feed thru events from the window driving to consumers  
GLWinFormControl is based on it, and uses OpenTk.GLControl as the winforms control to receive all key/mouse events from  
GLControlDisplay is a class based on it so that it can dispatch events in the same way  
```csharp
public interface GLWindowControl
```

Derived  
&#8627; [GLWinFormControl](WinForm.GLWinFormControl 'GLOFC.WinForm.GLWinFormControl')  
***
# Properties
<a name='GLOFC_GLWindowControl_ElapsedTimems'></a>
***
### GLWindowControl.ElapsedTimems Property
Get elapsed time of run 
```csharp
ulong ElapsedTimems { get; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
<a name='GLOFC_GLWindowControl_Focused'></a>
***
### GLWindowControl.Focused Property
Is GL window focused? 
```csharp
bool Focused { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLWindowControl_GLWindowControlScreenRectangle'></a>
***
### GLWindowControl.GLWindowControlScreenRectangle Property
Get screen rectangle of gl window 
```csharp
System.Drawing.Rectangle GLWindowControlScreenRectangle { get; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')
  
<a name='GLOFC_GLWindowControl_Height'></a>
***
### GLWindowControl.Height Property
Screen height
```csharp
int Height { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GLWindowControl_KeyDown'></a>
***
### GLWindowControl.KeyDown Property
Key down call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_KeyPress'></a>
***
### GLWindowControl.KeyPress Property
Key press call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyPress { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_KeyUp'></a>
***
### GLWindowControl.KeyUp Property
Key up call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLKeyEventArgs> KeyUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseClick'></a>
***
### GLWindowControl.MouseClick Property
Mouse click call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseDoubleClick'></a>
***
### GLWindowControl.MouseDoubleClick Property
Mouse double click call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseDoubleClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseDown'></a>
***
### GLWindowControl.MouseDown Property
Mouse down call back 
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseEnter'></a>
***
### GLWindowControl.MouseEnter Property
Mouse enter call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseEnter { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseLeave'></a>
***
### GLWindowControl.MouseLeave Property
Mouse leave call back 
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseLeave { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseMove'></a>
***
### GLWindowControl.MouseMove Property
Mouse move call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseMove { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MousePosition'></a>
***
### GLWindowControl.MousePosition Property
Get mouse position in gl window 
```csharp
System.Drawing.Point MousePosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLWindowControl_MouseUp'></a>
***
### GLWindowControl.MouseUp Property
Mouse up call back 
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseWheel'></a>
***
### GLWindowControl.MouseWheel Property
Mouse wheel call back
```csharp
System.Action<GLOFC.GLWindowControl,GLOFC.GLMouseEventArgs> MouseWheel { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GLWindowControl_MouseWindowPosition'></a>
***
### GLWindowControl.MouseWindowPosition Property
Get mouse screen position taking into consideration the viewport/scaling etc
```csharp
System.Drawing.Point MouseWindowPosition { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLWindowControl_Paint'></a>
***
### GLWindowControl.Paint Property
Paint call back. ulong is elapsed time in ms 
```csharp
System.Action<ulong> Paint { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GLWindowControl_Profile'></a>
***
### GLWindowControl.Profile Property
GL profile 
```csharp
GLOFC.GLWindowControl.GLProfile Profile { get; }
```
##### Property Value
[GLProfile](GLWindowControl#GLOFC.GLWindowControl.GLProfile 'GLOFC.GLWindowControl.GLProfile')
  
<a name='GLOFC_GLWindowControl_Resize'></a>
***
### GLWindowControl.Resize Property
Resize call back 
```csharp
System.Action<GLOFC.GLWindowControl> Resize { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GLWindowControl_Size'></a>
***
### GLWindowControl.Size Property
Screen size
```csharp
System.Drawing.Size Size { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GLWindowControl_Width'></a>
***
### GLWindowControl.Width Property
Screen width 
```csharp
int Width { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GLWindowControl_EnsureCurrentContext()'></a>
***
### GLWindowControl.EnsureCurrentContext() Method
```csharp
void EnsureCurrentContext();
```
  
<a name='GLOFC_GLWindowControl_Invalidate()'></a>
***
### GLWindowControl.Invalidate() Method
Invalidate window 
```csharp
void Invalidate();
```
  
<a name='GLOFC_GLWindowControl_IsCurrent()'></a>
***
### GLWindowControl.IsCurrent() Method
Is context current to opengl 
```csharp
bool IsCurrent();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLWindowControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)'></a>
***
### GLWindowControl.SetCursor(GLCursorType) Method
Set the cursor type
```csharp
void SetCursor(GLOFC.GLWindowControl.GLCursorType t);
```
##### Parameters
<a name='GLOFC_GLWindowControl_SetCursor(GLOFC_GLWindowControl_GLCursorType)_t'></a>
`t` [GLCursorType](GLWindowControl#GLOFC.GLWindowControl.GLCursorType 'GLOFC.GLWindowControl.GLCursorType')  
  
  
***
# Enums
<a name='GLOFC_GLWindowControl_GLCursorType'></a>
***
### GLWindowControl.GLCursorType Enum
Cursor type
```csharp
public enum GLWindowControl.GLCursorType

```
##### Fields
<a name='GLOFC_GLWindowControl_GLCursorType_EW'></a>
`EW` 3  
EW 
  
<a name='GLOFC_GLWindowControl_GLCursorType_Move'></a>
`Move` 4  
Move
  
<a name='GLOFC_GLWindowControl_GLCursorType_Normal'></a>
`Normal` 0  
Normal 
  
<a name='GLOFC_GLWindowControl_GLCursorType_NS'></a>
`NS` 2  
NS 
  
<a name='GLOFC_GLWindowControl_GLCursorType_NWSE'></a>
`NWSE` 5  
NWSE
  
<a name='GLOFC_GLWindowControl_GLCursorType_Wait'></a>
`Wait` 1  
Wait 
  
  
<a name='GLOFC_GLWindowControl_GLProfile'></a>
***
### GLWindowControl.GLProfile Enum
GL Profile Type dependant on GL version requested 
```csharp
public enum GLWindowControl.GLProfile

```
##### Fields
<a name='GLOFC_GLWindowControl_GLProfile_Compatibility'></a>
`Compatibility` 0  
Compatibility Profile 
  
<a name='GLOFC_GLWindowControl_GLProfile_Core'></a>
`Core` 1  
Core Profile (3.1+) 
  
  
