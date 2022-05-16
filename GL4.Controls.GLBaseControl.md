##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](Class-List#GLOFC.GL4.Controls 'GLOFC.GL4.Controls')
***
### GLBaseControl Class
Base class for all controls  
```csharp
public abstract class GLBaseControl :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLBaseControl  

Derived  
&#8627; [GLControlDisplay](GL4.Controls.GLControlDisplay 'GLOFC.GL4.Controls.GLControlDisplay')  
&#8627; [GLDataGridView](GL4.Controls.GLDataGridView 'GLOFC.GL4.Controls.GLDataGridView')  
&#8627; [GLForeDisplayBase](GL4.Controls.GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase')  
&#8627; [GLImageBase](GL4.Controls.GLImageBase 'GLOFC.GL4.Controls.GLImageBase')  
&#8627; [GLPanel](GL4.Controls.GLPanel 'GLOFC.GL4.Controls.GLPanel')  
&#8627; [GLScrollBar](GL4.Controls.GLScrollBar 'GLOFC.GL4.Controls.GLScrollBar')  
&#8627; [GLScrollPanelScrollBar](GL4.Controls.GLScrollPanelScrollBar 'GLOFC.GL4.Controls.GLScrollPanelScrollBar')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_Themer'></a>
***
### GLBaseControl.Themer Field
Hook to theme controls as they are added to the display 
```csharp
public static Action<GLBaseControl> Themer;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLBaseControl_Anchor'></a>
***
### GLBaseControl.Anchor Property
Anchor, applied when Dock=None, allows the control to be anchored to the Right and/or Bottom of the window
```csharp
public GLOFC.GL4.Controls.GLBaseControl.AnchorType Anchor { get; set; }
```
##### Property Value
[AnchorType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.AnchorType 'GLOFC.GL4.Controls.GLBaseControl.AnchorType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Animators'></a>
***
### GLBaseControl.Animators Property
List of animators for this control 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.IGLControlAnimation> Animators { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[IGLControlAnimation](GLOFC_GL4_Controls_IGLControlAnimation 'GLOFC.GL4.Controls.IGLControlAnimation')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AutoSize'></a>
***
### GLBaseControl.AutoSize Property
Autosize the control if supported
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BackColor'></a>
***
### GLBaseControl.BackColor Property
Back color of control 
```csharp
public System.Drawing.Color BackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BackColorGradientAlt'></a>
***
### GLBaseControl.BackColorGradientAlt Property
Back color alternate colour when gradient is on 
```csharp
public System.Drawing.Color BackColorGradientAlt { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BackColorGradientDir'></a>
***
### GLBaseControl.BackColorGradientDir Property
Back color gradient direction 
```csharp
public int BackColorGradientDir { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BorderColor'></a>
***
### GLBaseControl.BorderColor Property
Border color 
```csharp
public System.Drawing.Color BorderColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BorderWidth'></a>
***
### GLBaseControl.BorderWidth Property
Border Width, 0 = off 
```csharp
public int BorderWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Bottom'></a>
***
### GLBaseControl.Bottom Property
Bottom of window
```csharp
public int Bottom { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Bounds'></a>
***
### GLBaseControl.Bounds Property
Bounds of the window, in parent co-ordinates 
```csharp
public System.Drawing.Rectangle Bounds { get; set; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientBottomMargin'></a>
***
### GLBaseControl.ClientBottomMargin Property
Client Bottom Margin: Includes margin, border line and padding
```csharp
public int ClientBottomMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientHeight'></a>
***
### GLBaseControl.ClientHeight Property
Client area height
```csharp
public int ClientHeight { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientHeightMargin'></a>
***
### GLBaseControl.ClientHeightMargin Property
Client Total Height of Margin: Includes margin, border line and padding
```csharp
public int ClientHeightMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientLeftMargin'></a>
***
### GLBaseControl.ClientLeftMargin Property
Client Left Margin: Includes margin, border line and padding
```csharp
public int ClientLeftMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientLocation'></a>
***
### GLBaseControl.ClientLocation Property
Client location top left as a Point
```csharp
public System.Drawing.Point ClientLocation { get; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientRectangle'></a>
***
### GLBaseControl.ClientRectangle Property
The client rectangle, in terms of the controls bounds
```csharp
public System.Drawing.Rectangle ClientRectangle { get; set; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientRightMargin'></a>
***
### GLBaseControl.ClientRightMargin Property
Client Right Margin: Includes margin, border line and padding
```csharp
public int ClientRightMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientSize'></a>
***
### GLBaseControl.ClientSize Property
Client area size
```csharp
public System.Drawing.Size ClientSize { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientTopMargin'></a>
***
### GLBaseControl.ClientTopMargin Property
Client Top Margin: Includes margin, border line and padding
```csharp
public int ClientTopMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientWidth'></a>
***
### GLBaseControl.ClientWidth Property
Client area width
```csharp
public int ClientWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ClientWidthMargin'></a>
***
### GLBaseControl.ClientWidthMargin Property
Client Total Width of Margin: Includes margin, border line and padding
```csharp
public int ClientWidthMargin { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Column'></a>
***
### GLBaseControl.Column Property
For table layouts, this is the column the control is placed in 
```csharp
public int Column { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ControlAdd'></a>
***
### GLBaseControl.ControlAdd Property
Control has been added.   
           Called first on parent with Para1=parent, Para2=child added.    
           Called second on child with Para1=parent, Para2=child  
           
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GL4.Controls.GLBaseControl> ControlAdd { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ControlRemove'></a>
***
### GLBaseControl.ControlRemove Property
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GL4.Controls.GLBaseControl> ControlRemove { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ControlsIZ'></a>
***
### GLBaseControl.ControlsIZ Property
The control list in inverse Z order. Read only. First is the most background window, last is the foreground window. 
```csharp
public virtual System.Collections.Generic.IList<GLOFC.GL4.Controls.GLBaseControl> ControlsIZ { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ControlsZ'></a>
***
### GLBaseControl.ControlsZ Property
The control list in Z order. Read only. First is the most foreground window, last is the background window. 
```csharp
public virtual System.Collections.Generic.IList<GLOFC.GL4.Controls.GLBaseControl> ControlsZ { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Cursor'></a>
***
### GLBaseControl.Cursor Property
Cursor shape which is displayed when hovering over this control 
```csharp
public GLOFC.GLWindowControl.GLCursorType Cursor { get; set; }
```
##### Property Value
[GLCursorType](GLWindowControl#GLOFC.GLWindowControl.GLCursorType 'GLOFC.GLWindowControl.GLCursorType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Dock'></a>
***
### GLBaseControl.Dock Property
Docking type
```csharp
public GLOFC.GL4.Controls.GLBaseControl.DockingType Dock { get; set; }
```
##### Property Value
[DockingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingMargin'></a>
***
### GLBaseControl.DockingMargin Property
Docking margin, allows docking to be offset from edge, for Left,Right,Bottom,Top  
```csharp
public GLOFC.GL4.Controls.GLBaseControl.MarginType DockingMargin { get; set; }
```
##### Property Value
[MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockPercent'></a>
***
### GLBaseControl.DockPercent Property
Docking percent of window, allows docked window width or height to be set to a percentage of the parent bounds, for Left,Right,Bottom,Top 
```csharp
public float DockPercent { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Enabled'></a>
***
### GLBaseControl.Enabled Property
Allow reporting and control of enabled state of control
```csharp
public bool Enabled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_EnableThemer'></a>
***
### GLBaseControl.EnableThemer Property
Allow theming of control using the static Themer
```csharp
public bool EnableThemer { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FlowOffsetPosition'></a>
***
### GLBaseControl.FlowOffsetPosition Property
For flow layouts, this allows an offset from the chosen flow position to be set. 
```csharp
public System.Drawing.Point FlowOffsetPosition { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Focusable'></a>
***
### GLBaseControl.Focusable Property
Is the control allowed to be focused? If set, it can get focus. if clear, clicking on it sets focus to null
```csharp
public virtual bool Focusable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusChanged'></a>
***
### GLBaseControl.FocusChanged Property
Focus of control or child of control has changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GL4.Controls.GLBaseControl.FocusEvent,GLOFC.GL4.Controls.GLBaseControl> FocusChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[FocusEvent](GLOFC_GL4_Controls_GLBaseControl#GLOFC_GL4_Controls_GLBaseControl_FocusEvent 'GLOFC.GL4.Controls.GLBaseControl.FocusEvent')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Focused'></a>
***
### GLBaseControl.Focused Property
Is control focused? 
```csharp
public virtual bool Focused { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Font'></a>
***
### GLBaseControl.Font Property
Font to draw text in 
```csharp
public System.Drawing.Font Font { get; set; }
```
##### Property Value
[System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FontChanged'></a>
***
### GLBaseControl.FontChanged Property
Font has changed
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> FontChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_GiveFocusToParent'></a>
***
### GLBaseControl.GiveFocusToParent Property
If set, focus is passed to parent if present if it does not reject it
```csharp
public virtual bool GiveFocusToParent { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_GlobalFocusChanged'></a>
***
### GLBaseControl.GlobalFocusChanged Property
Called whenever the focus changed, Para1=from, Para2=to. Either may be null.  
            Only active on GLControlDisplay
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GL4.Controls.GLBaseControl> GlobalFocusChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_GlobalMouseClick'></a>
***
### GLBaseControl.GlobalMouseClick Property
Called when an control has been clicked, indicating control and mouse arguments  
            Only active on GLControlDisplay
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> GlobalMouseClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_GlobalMouseDown'></a>
***
### GLBaseControl.GlobalMouseDown Property
Called when an control has had mouse down, indicating control and mouse arguments.  If not over a control, GLBaseControl is null  
            Only active on GLControlDisplay
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> GlobalMouseDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_GlobalMouseMove'></a>
***
### GLBaseControl.GlobalMouseMove Property
Called when the mouse is moved. Mouse arguments give control its over and location  
            Only active on GLControlDisplay
```csharp
public System.Action<GLOFC.GLMouseEventArgs> GlobalMouseMove { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Height'></a>
***
### GLBaseControl.Height Property
Height of window
```csharp
public int Height { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Hover'></a>
***
### GLBaseControl.Hover Property
Is control currently being hovered over? 
```csharp
public bool Hover { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_InvalidateOnEnterLeave'></a>
***
### GLBaseControl.InvalidateOnEnterLeave Property
Invalid control on mouse enter or leave 
```csharp
public bool InvalidateOnEnterLeave { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_InvalidateOnFocusChange'></a>
***
### GLBaseControl.InvalidateOnFocusChange Property
Invalid control on focus gained or lost 
```csharp
public bool InvalidateOnFocusChange { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_InvalidateOnMouseDownUp'></a>
***
### GLBaseControl.InvalidateOnMouseDownUp Property
Invalid control on mouse down or up 
```csharp
public bool InvalidateOnMouseDownUp { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_InvalidateOnMouseMove'></a>
***
### GLBaseControl.InvalidateOnMouseMove Property
Invalid control on mouse move 
```csharp
public bool InvalidateOnMouseMove { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_IsFontDefined'></a>
***
### GLBaseControl.IsFontDefined Property
Is font defined at this level, or inherited 
```csharp
public bool IsFontDefined { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_KeyDown'></a>
***
### GLBaseControl.KeyDown Property
Key down action. Passed control and key events arguments
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLKeyEventArgs> KeyDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_KeyPress'></a>
***
### GLBaseControl.KeyPress Property
Key press action. Passed control and key events arguments
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLKeyEventArgs> KeyPress { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_KeyUp'></a>
***
### GLBaseControl.KeyUp Property
Key up action. Passed control and key events arguments
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLKeyEventArgs> KeyUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_LayoutSuspended'></a>
***
### GLBaseControl.LayoutSuspended Property
Return if layout is suspended 
```csharp
public bool LayoutSuspended { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Left'></a>
***
### GLBaseControl.Left Property
Left of window 
```csharp
public int Left { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_LevelBitmap'></a>
***
### GLBaseControl.LevelBitmap Property
Level bitmap. Only for scroll panels and top level controls. For information only. 
```csharp
public System.Drawing.Bitmap LevelBitmap { get; }
```
##### Property Value
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Location'></a>
***
### GLBaseControl.Location Property
Top left location of window
```csharp
public System.Drawing.Point Location { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Margin'></a>
***
### GLBaseControl.Margin Property
Margin: between the windows bounds and the border line
```csharp
public GLOFC.GL4.Controls.GLBaseControl.MarginType Margin { get; set; }
```
##### Property Value
[MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MaximumSize'></a>
***
### GLBaseControl.MaximumSize Property
Maximum size allowed 
```csharp
public System.Drawing.Size MaximumSize { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MinimumSize'></a>
***
### GLBaseControl.MinimumSize Property
Minimum size allowed 
```csharp
public System.Drawing.Size MinimumSize { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseButtonsDown'></a>
***
### GLBaseControl.MouseButtonsDown Property
When control is hovered over, this is the mouse button state 
```csharp
public GLOFC.GLMouseEventArgs.MouseButtons MouseButtonsDown { get; set; }
```
##### Property Value
[MouseButtons](GLMouseEventArgs#GLOFC.GLMouseEventArgs.MouseButtons 'GLOFC.GLMouseEventArgs.MouseButtons')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseClick'></a>
***
### GLBaseControl.MouseClick Property
Mouse mouse click action. Passed control and mouse events arguments.  
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseDoubleClick'></a>
***
### GLBaseControl.MouseDoubleClick Property
Mouse double click action. Passed control and mouse events arguments. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseDoubleClick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseDown'></a>
***
### GLBaseControl.MouseDown Property
Mouse down action. Passed control and mouse events arguments. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseDown { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseEnter'></a>
***
### GLBaseControl.MouseEnter Property
Mouse enter action. Passed control and mouse events arguments. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseEnter { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseLeave'></a>
***
### GLBaseControl.MouseLeave Property
Mouse leave action. Passed control and mouse events arguments
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseLeave { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseMove'></a>
***
### GLBaseControl.MouseMove Property
Mouse move action. Passed control and mouse events arguments.  
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseMove { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseUp'></a>
***
### GLBaseControl.MouseUp Property
Mouse up action. Passed control and mouse events arguments. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseUp { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MouseWheel'></a>
***
### GLBaseControl.MouseWheel Property
Mouse wheel click action. Passed control and mouse events arguments. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> MouseWheel { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Moved'></a>
***
### GLBaseControl.Moved Property
Control has moved 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> Moved { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Name'></a>
***
### GLBaseControl.Name Property
Name of control 
```csharp
public string Name { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Opacity'></a>
***
### GLBaseControl.Opacity Property
For top level controls only, its Opacity
```csharp
public float Opacity { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Padding'></a>
***
### GLBaseControl.Padding Property
Padding: between the border line and client area 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.PaddingType Padding { get; set; }
```
##### Property Value
[PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Parent'></a>
***
### GLBaseControl.Parent Property
Parent of control. 
```csharp
public GLOFC.GL4.Controls.GLBaseControl Parent { get; }
```
##### Property Value
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_RejectFocus'></a>
***
### GLBaseControl.RejectFocus Property
If set, focus is never given to the control or the focus changed from current by clicking on it 
```csharp
public virtual bool RejectFocus { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Resize'></a>
***
### GLBaseControl.Resize Property
Control has changed size 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> Resize { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Right'></a>
***
### GLBaseControl.Right Property
Right of window
```csharp
public int Right { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Row'></a>
***
### GLBaseControl.Row Property
For table layouts, this is the row the control is placed in 
```csharp
public int Row { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ScaledSize'></a>
***
### GLBaseControl.ScaledSize Property
Return the size on screen after scaling
```csharp
public System.Drawing.Size ScaledSize { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ScaleWindow'></a>
***
### GLBaseControl.ScaleWindow Property
Only for top level controls, they can be presented scaled 0..1 (normal) ..N
```csharp
public System.Nullable<System.Drawing.SizeF> ScaleWindow { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ScrollOffset'></a>
***
### GLBaseControl.ScrollOffset Property
The scroll offset for scrollable panels
```csharp
public System.Drawing.Point ScrollOffset { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Size'></a>
***
### GLBaseControl.Size Property
Size of window
```csharp
public System.Drawing.Size Size { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_TabOrder'></a>
***
### GLBaseControl.TabOrder Property
Tab order number, lowest wins the form focus
```csharp
public int TabOrder { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Tag'></a>
***
### GLBaseControl.Tag Property
User tag data for control
```csharp
public object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_this_string_'></a>
***
### GLBaseControl.this[string] Property
Find control by name. Null if not found
```csharp
public GLOFC.GL4.Controls.GLBaseControl this[string s] { get; }
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_this_string__s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Property Value
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ToolTipText'></a>
***
### GLBaseControl.ToolTipText Property
Tool tip text to display for this control 
```csharp
public string ToolTipText { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Top'></a>
***
### GLBaseControl.Top Property
Top of window
```csharp
public int Top { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_TopMost'></a>
***
### GLBaseControl.TopMost Property
TopMost, set to force window to top and stay there 
```csharp
public bool TopMost { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Visible'></a>
***
### GLBaseControl.Visible Property
Allow reporting and control of visibility of control
```csharp
public bool Visible { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Width'></a>
***
### GLBaseControl.Width Property
Width of window
```csharp
public int Width { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLBaseControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)'></a>
***
### GLBaseControl.Add(GLBaseControl, bool) Method
Attach control as child of control  
```csharp
public virtual void Add(GLOFC.GL4.Controls.GLBaseControl child, bool atback=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Child control
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_atback'></a>
`atback` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
False, at front of Z order, True, at back
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AddItems(System_Collections_Generic_IEnumerable_GLOFC_GL4_Controls_GLBaseControl_)'></a>
***
### GLBaseControl.AddItems(IEnumerable&lt;GLBaseControl&gt;) Method
Add a range of items to this control as children 
```csharp
public virtual void AddItems(System.Collections.Generic.IEnumerable<GLOFC.GL4.Controls.GLBaseControl> list);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_AddItems(System_Collections_Generic_IEnumerable_GLOFC_GL4_Controls_GLBaseControl_)_list'></a>
`list` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AddToDesktop(GLOFC_GL4_Controls_GLBaseControl_bool)'></a>
***
### GLBaseControl.AddToDesktop(GLBaseControl, bool) Method
Attach control to desktop  
```csharp
public virtual bool AddToDesktop(GLOFC.GL4.Controls.GLBaseControl child, bool atback=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_AddToDesktop(GLOFC_GL4_Controls_GLBaseControl_bool)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Control
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AddToDesktop(GLOFC_GL4_Controls_GLBaseControl_bool)_atback'></a>
`atback` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
False, at front of Z order, True, at back
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if added
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ApplyToControlOfName(string_System_Action_GLOFC_GL4_Controls_GLBaseControl__bool)'></a>
***
### GLBaseControl.ApplyToControlOfName(string, Action&lt;GLBaseControl&gt;, bool) Method
Apply action to all child controls of this name.   
           Wildcards ? * can be used. Action can close the control if required.  
           
```csharp
public void ApplyToControlOfName(string wildcardname, System.Action<GLOFC.GL4.Controls.GLBaseControl> act, bool recurse=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_ApplyToControlOfName(string_System_Action_GLOFC_GL4_Controls_GLBaseControl__bool)_wildcardname'></a>
`wildcardname` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ApplyToControlOfName(string_System_Action_GLOFC_GL4_Controls_GLBaseControl__bool)_act'></a>
`act` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ApplyToControlOfName(string_System_Action_GLOFC_GL4_Controls_GLBaseControl__bool)_recurse'></a>
`recurse` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BringToFront()'></a>
***
### GLBaseControl.BringToFront() Method
Bring control to the front of the Z order. True if already at front. 
```csharp
public virtual bool BringToFront();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_BringToFront(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLBaseControl.BringToFront(GLBaseControl) Method
Bring child to the front of its parent Z order. True if already at front. 
```csharp
public virtual bool BringToFront(GLOFC.GL4.Controls.GLBaseControl child);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_BringToFront(GLOFC_GL4_Controls_GLBaseControl)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Detach(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLBaseControl.Detach(GLBaseControl) Method
Remove child control from parent, but do not dispose of it or its children, and maintain all child relationship to it. Control can be reattached
```csharp
public static void Detach(GLOFC.GL4.Controls.GLBaseControl child);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_Detach(GLOFC_GL4_Controls_GLBaseControl)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindControlOver(System_Drawing_Point_System_Drawing_Point)'></a>
***
### GLBaseControl.FindControlOver(Point, Point) Method
Find control over Point  
```csharp
public GLOFC.GL4.Controls.GLBaseControl FindControlOver(System.Drawing.Point coords, out System.Drawing.Point offset);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_FindControlOver(System_Drawing_Point_System_Drawing_Point)_coords'></a>
`coords` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Screen co-ordinates
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindControlOver(System_Drawing_Point_System_Drawing_Point)_offset'></a>
`offset` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Return offset of point within bounds of the control
  
##### Returns
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Control or null if not over any control
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindControlUnderDisplay()'></a>
***
### GLBaseControl.FindControlUnderDisplay() Method
Find the control under the top level display control which this control belongs to. Null if can't find 
```csharp
public GLOFC.GL4.Controls.GLBaseControl FindControlUnderDisplay();
```
##### Returns
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindDisplay()'></a>
***
### GLBaseControl.FindDisplay() Method
Find the top level display control. 
```csharp
public GLOFC.GL4.Controls.GLControlDisplay FindDisplay();
```
##### Returns
[GLControlDisplay](GL4.Controls.GLControlDisplay 'GLOFC.GL4.Controls.GLControlDisplay')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindForm()'></a>
***
### GLBaseControl.FindForm() Method
Find a form, if the control is part of a form. Null if not 
```csharp
public GLOFC.GL4.Controls.GLForm FindForm();
```
##### Returns
[GLForm](GL4.Controls.GLForm 'GLOFC.GL4.Controls.GLForm')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindNextTabChild(int_bool)'></a>
***
### GLBaseControl.FindNextTabChild(int, bool) Method
Find next tab, either forward or backwards, from this tab number
```csharp
public GLOFC.GL4.Controls.GLBaseControl FindNextTabChild(int tabno, bool forward=true);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_FindNextTabChild(int_bool)_tabno'></a>
`tabno` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindNextTabChild(int_bool)_forward'></a>
`forward` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindScaler()'></a>
***
### GLBaseControl.FindScaler() Method
Find scale between this control and the desktop
```csharp
public System.Drawing.SizeF FindScaler();
```
##### Returns
[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindScreenCoords(System_Drawing_Point_bool)'></a>
***
### GLBaseControl.FindScreenCoords(Point, bool) Method
Find screen co-ordinates of control  
```csharp
public System.Drawing.Point FindScreenCoords(System.Drawing.Point offset, bool clientpos=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_FindScreenCoords(System_Drawing_Point_bool)_offset'></a>
`offset` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Offset in control, either bounds or client, dependent on clientpos
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FindScreenCoords(System_Drawing_Point_bool)_clientpos'></a>
`clientpos` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Offset is bounds if false, client if true
  
##### Returns
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Screen co-ordinate
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Invalidate()'></a>
***
### GLBaseControl.Invalidate() Method
Invalidate control and repaint.  Children will also repaint. 
```csharp
public virtual void Invalidate();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_InvalidateLayout()'></a>
***
### GLBaseControl.InvalidateLayout() Method
Invalidate and relayout
```csharp
public void InvalidateLayout();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLBaseControl.IsThisOrChildOf(GLBaseControl) Method
Return if this control is us or a child of us.
```csharp
public virtual bool IsThisOrChildOf(GLOFC.GL4.Controls.GLBaseControl ctrl);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)_ctrl'></a>
`ctrl` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_IsThisOrChildrenFocused()'></a>
***
### GLBaseControl.IsThisOrChildrenFocused() Method
Return if this control or a child is focused 
```csharp
public virtual bool IsThisOrChildrenFocused();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ParentInvalidateLayout()'></a>
***
### GLBaseControl.ParentInvalidateLayout() Method
Invalidate and layout the parent, and therefore this control (since it the parent invalidates, all children get redrawn)
```csharp
public void ParentInvalidateLayout();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PerformLayout()'></a>
***
### GLBaseControl.PerformLayout() Method
Perform layout on all children, consisting first of sizing, then of laying out with their sizes
```csharp
public void PerformLayout();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_Remove(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLBaseControl.Remove(GLBaseControl) Method
Remove child control from parent, and disposes of it and all its children. Control is now not reattachable.
```csharp
public static void Remove(GLOFC.GL4.Controls.GLBaseControl child);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_Remove(GLOFC_GL4_Controls_GLBaseControl)_child'></a>
`child` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_ResumeLayout()'></a>
***
### GLBaseControl.ResumeLayout() Method
Resume layout. Will perform an immediate layout if required
```csharp
public void ResumeLayout();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SetFocus()'></a>
***
### GLBaseControl.SetFocus() Method
Set focus to this control 
```csharp
public virtual bool SetFocus();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SetMarginBorderWidth(GLOFC_GL4_Controls_GLBaseControl_MarginType_int_System_Drawing_Color_GLOFC_GL4_Controls_GLBaseControl_PaddingType)'></a>
***
### GLBaseControl.SetMarginBorderWidth(MarginType, int, Color, PaddingType) Method
Set up margin, border width, and padding quickly 
```csharp
public void SetMarginBorderWidth(GLOFC.GL4.Controls.GLBaseControl.MarginType m, int borderw, System.Drawing.Color borderc, GLOFC.GL4.Controls.GLBaseControl.PaddingType p);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_SetMarginBorderWidth(GLOFC_GL4_Controls_GLBaseControl_MarginType_int_System_Drawing_Color_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_m'></a>
`m` [MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SetMarginBorderWidth(GLOFC_GL4_Controls_GLBaseControl_MarginType_int_System_Drawing_Color_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_borderw'></a>
`borderw` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SetMarginBorderWidth(GLOFC_GL4_Controls_GLBaseControl_MarginType_int_System_Drawing_Color_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_borderc'></a>
`borderc` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SetMarginBorderWidth(GLOFC_GL4_Controls_GLBaseControl_MarginType_int_System_Drawing_Color_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_p'></a>
`p` [PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_SuspendLayout()'></a>
***
### GLBaseControl.SuspendLayout() Method
Call to halt layout. On creation, layout is suspended on the new control.  On Add, layout count is reset to zero and layout can occur
```csharp
public void SuspendLayout();
```
  
<a name='GLOFC_GL4_Controls_GLBaseControl_VisibleChildArea(System_Predicate_GLOFC_GL4_Controls_GLBaseControl_)'></a>
***
### GLBaseControl.VisibleChildArea(Predicate&lt;GLBaseControl&gt;) Method
Return area needed for visible children, with an optional test to reject children from the test
```csharp
public System.Drawing.Rectangle VisibleChildArea(System.Predicate<GLOFC.GL4.Controls.GLBaseControl> test=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_VisibleChildArea(System_Predicate_GLOFC_GL4_Controls_GLBaseControl_)_test'></a>
`test` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
  
##### Returns
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
#### Structs
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType'></a>
***
### GLBaseControl.MarginType Struct
Margin for control. Margin is between the bounds of the control and the border line 
```csharp
public struct GLBaseControl.MarginType
```
***
# Constructors
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int)'></a>
***
### GLBaseControl.MarginType.MarginType(int) Constructor
Construct with same value for all four margins
```csharp
public MarginType(int pad=0);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int)_pad'></a>
`pad` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int_int_int_int)'></a>
***
### GLBaseControl.MarginType.MarginType(int, int, int, int) Constructor
Construct with all four margins 
```csharp
public MarginType(int left, int top, int right, int bottom);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int_int_int_int)_left'></a>
`left` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int_int_int_int)_top'></a>
`top` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int_int_int_int)_right'></a>
`right` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_MarginType(int_int_int_int)_bottom'></a>
`bottom` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Bottom'></a>
***
### GLBaseControl.MarginType.Bottom Field
Bottom margin 
```csharp
public int Bottom;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Left'></a>
***
### GLBaseControl.MarginType.Left Field
Left margin 
```csharp
public int Left;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Right'></a>
***
### GLBaseControl.MarginType.Right Field
Right margin 
```csharp
public int Right;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Top'></a>
***
### GLBaseControl.MarginType.Top Field
Top margin 
```csharp
public int Top;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_TotalHeight'></a>
***
### GLBaseControl.MarginType.TotalHeight Property
Give total vertical margin (top+bottom)
```csharp
public int TotalHeight { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_TotalWidth'></a>
***
### GLBaseControl.MarginType.TotalWidth Property
Give total horizonal margin (left+right)
```csharp
public int TotalWidth { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Equals(object)'></a>
***
### GLBaseControl.MarginType.Equals(object) Method
Test if equals 
```csharp
public override bool Equals(object other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_Equals(object)_other'></a>
`other` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_GetHashCode()'></a>
***
### GLBaseControl.MarginType.GetHashCode() Method
Get Hash 
```csharp
public override int GetHashCode();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_ToString()'></a>
***
### GLBaseControl.MarginType.ToString() Method
Get string description 
```csharp
public override string ToString();
```
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Operators
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)'></a>
***
### GLBaseControl.MarginType.operator ==(MarginType, MarginType) Operator
Test for equality
```csharp
public static bool operator ==(GLOFC.GL4.Controls.GLBaseControl.MarginType l, GLOFC.GL4.Controls.GLBaseControl.MarginType r);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)_l'></a>
`l` [MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)_r'></a>
`r` [MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)'></a>
***
### GLBaseControl.MarginType.operator !=(MarginType, MarginType) Operator
Test for inequality 
```csharp
public static bool operator !=(GLOFC.GL4.Controls.GLBaseControl.MarginType l, GLOFC.GL4.Controls.GLBaseControl.MarginType r);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)_l'></a>
`l` [MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_MarginType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_MarginType_GLOFC_GL4_Controls_GLBaseControl_MarginType)_r'></a>
`r` [MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType'></a>
***
### GLBaseControl.PaddingType Struct
Padding for control. Padding is between the border line and the client area. 
```csharp
public struct GLBaseControl.PaddingType
```
***
# Constructors
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int)'></a>
***
### GLBaseControl.PaddingType.PaddingType(int) Constructor
Construct with the same value for all four pads
```csharp
public PaddingType(int pad=0);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int)_pad'></a>
`pad` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int_int_int_int)'></a>
***
### GLBaseControl.PaddingType.PaddingType(int, int, int, int) Constructor
Construct with all four pads
```csharp
public PaddingType(int left, int top, int right, int bottom);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int_int_int_int)_left'></a>
`left` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int_int_int_int)_top'></a>
`top` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int_int_int_int)_right'></a>
`right` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_PaddingType(int_int_int_int)_bottom'></a>
`bottom` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Bottom'></a>
***
### GLBaseControl.PaddingType.Bottom Field
Bottom  pad
```csharp
public int Bottom;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Left'></a>
***
### GLBaseControl.PaddingType.Left Field
Left pad 
```csharp
public int Left;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Right'></a>
***
### GLBaseControl.PaddingType.Right Field
Right pad 
```csharp
public int Right;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Top'></a>
***
### GLBaseControl.PaddingType.Top Field
Top pad
```csharp
public int Top;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_TotalHeight'></a>
***
### GLBaseControl.PaddingType.TotalHeight Property
Give total vertical pad (top+bottom)
```csharp
public int TotalHeight { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_TotalWidth'></a>
***
### GLBaseControl.PaddingType.TotalWidth Property
Give total horizonal pad (left+right)
```csharp
public int TotalWidth { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Equals(object)'></a>
***
### GLBaseControl.PaddingType.Equals(object) Method
Test if equals 
```csharp
public override bool Equals(object other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_Equals(object)_other'></a>
`other` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_GetHashCode()'></a>
***
### GLBaseControl.PaddingType.GetHashCode() Method
Get Hash 
```csharp
public override int GetHashCode();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_ToString()'></a>
***
### GLBaseControl.PaddingType.ToString() Method
Get string description
```csharp
public override string ToString();
```
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Operators
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)'></a>
***
### GLBaseControl.PaddingType.operator ==(PaddingType, PaddingType) Operator
Test for equality
```csharp
public static bool operator ==(GLOFC.GL4.Controls.GLBaseControl.PaddingType l, GLOFC.GL4.Controls.GLBaseControl.PaddingType r);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_l'></a>
`l` [PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Equality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_r'></a>
`r` [PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)'></a>
***
### GLBaseControl.PaddingType.operator !=(PaddingType, PaddingType) Operator
Test for inequality 
```csharp
public static bool operator !=(GLOFC.GL4.Controls.GLBaseControl.PaddingType l, GLOFC.GL4.Controls.GLBaseControl.PaddingType r);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_l'></a>
`l` [PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_PaddingType_op_Inequality(GLOFC_GL4_Controls_GLBaseControl_PaddingType_GLOFC_GL4_Controls_GLBaseControl_PaddingType)_r'></a>
`r` [PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLBaseControl_AnchorType'></a>
***
### GLBaseControl.AnchorType Enum
Anchor type of control (Docking must be None)
```csharp
public enum GLBaseControl.AnchorType

```
##### Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_AnchorType_AutoPlacement'></a>
`AutoPlacement` 16  
Indicate control is autoplaced. Used by controls on specific types of forms to indicate the form will autoplace it during layout
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AnchorType_Bottom'></a>
`Bottom` 8  
Anchor to bottom edge 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AnchorType_None'></a>
`None` 0  
No anchor, keep in place 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_AnchorType_Right'></a>
`Right` 2  
Anchor to right edge 
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType'></a>
***
### GLBaseControl.DockingType Enum
Docking type of control to parent 
```csharp
public enum GLBaseControl.DockingType

```
##### Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Bottom'></a>
`Bottom` 17  
Across bottom (offset by dockingmargin). Height determined by either Height (DockPercent=0) or DockPercent of parents height
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_BottomCentre'></a>
`BottomCentre` 18  
Centered on Bottom (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_BottomLeft'></a>
`BottomLeft` 19  
Aligned to Bottom Left (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_BottomRight'></a>
`BottomRight` 20  
Aligned to Bottom Right (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Center'></a>
`Center` 2  
Centre in parent with selected width/height (limited to parent client size) 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Fill'></a>
`Fill` 1  
Fill to parent client size 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Height'></a>
`Height` 4  
Place full height, at given Left and Width 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Left'></a>
`Left` 5  
Full height on Left (offset by dockingmargin). Width determined by either Width (DockPercent=0) or DockPercent of parents width
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_LeftBottom'></a>
`LeftBottom` 8  
Aligned to Left Bottom (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_LeftCenter'></a>
`LeftCenter` 6  
Centered on Left (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_LeftTop'></a>
`LeftTop` 7  
Aligned to Left Top (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_None'></a>
`None` 0  
No dock, place at Bounds 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Right'></a>
`Right` 9  
Full height on Right (offset by dockingmargin). Width determined by either Width (DockPercent=0) or DockPercent of parents width
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_RightBottom'></a>
`RightBottom` 12  
Aligned to Right Bottom (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_RightCenter'></a>
`RightCenter` 10  
Centered on Right (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_RightTop'></a>
`RightTop` 11  
Aligned to Right Top (offset by dockingmargin). Height set by Height, Width determined by either Width (DockPercent=0) or DockPercent of parents width.
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Top'></a>
`Top` 13  
Across top (offset by dockingmargin). Height determined by either Height (DockPercent=0) or DockPercent of parents height
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_TopCenter'></a>
`TopCenter` 14  
Centered on Top (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_TopLeft'></a>
`TopLeft` 15  
Aligned to Top Left (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_TopRight'></a>
`TopRight` 16  
Aligned to Top Right (offset by dockingmargin). Width set by Width, Height determined by either Height (DockPercent=0) or DockPercent of parents height 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_DockingType_Width'></a>
`Width` 3  
Place full width, at given Top and Height 
  
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusEvent'></a>
***
### GLBaseControl.FocusEvent Enum
Focus event type 
```csharp
public enum GLBaseControl.FocusEvent

```
##### Fields
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusEvent_ChildDeactive'></a>
`ChildDeactive` 3  
Child has deactivated 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusEvent_ChildFocused'></a>
`ChildFocused` 2  
Child has focused 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusEvent_Deactive'></a>
`Deactive` 1  
Control has deactivated 
  
<a name='GLOFC_GL4_Controls_GLBaseControl_FocusEvent_Focused'></a>
`Focused` 0  
Control has focused
  
  
