##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLScrollPanelScrollBar Class
Panel with scroll bar  
```csharp
public class GLScrollPanelScrollBar : GLOFC.GL4.Controls.GLBaseControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLScrollPanelScrollBar  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_GLScrollPanelScrollBar(string)'></a>
***
### GLScrollPanelScrollBar.GLScrollPanelScrollBar(string) Constructor
Empty Construct
```csharp
public GLScrollPanelScrollBar(string name="SPSB?");
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_GLScrollPanelScrollBar(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_GLScrollPanelScrollBar(string_System_Drawing_Rectangle)'></a>
***
### GLScrollPanelScrollBar.GLScrollPanelScrollBar(string, Rectangle) Constructor
Construct with name and location 
```csharp
public GLScrollPanelScrollBar(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_GLScrollPanelScrollBar(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_GLScrollPanelScrollBar(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_AutoSize'></a>
***
### GLScrollPanelScrollBar.AutoSize Property
Disable autosize 
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_ControlsIZ'></a>
***
### GLScrollPanelScrollBar.ControlsIZ Property
Controls of panel in inverse Z order
```csharp
public override System.Collections.Generic.IList<GLOFC.GL4.Controls.GLBaseControl> ControlsIZ { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_ControlsZ'></a>
***
### GLScrollPanelScrollBar.ControlsZ Property
Controls of panel in Z order
```csharp
public override System.Collections.Generic.IList<GLOFC.GL4.Controls.GLBaseControl> ControlsZ { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_EnableHorzScrolling'></a>
***
### GLScrollPanelScrollBar.EnableHorzScrolling Property
Enable horizontal scroll bar 
```csharp
public bool EnableHorzScrolling { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_EnableVertScrolling'></a>
***
### GLScrollPanelScrollBar.EnableVertScrolling Property
Enable vertical scroll bar
```csharp
public bool EnableVertScrolling { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_ScrollBackColor'></a>
***
### GLScrollPanelScrollBar.ScrollBackColor Property
Scroll panelback color
```csharp
public System.Drawing.Color ScrollBackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_ScrollBarTheme'></a>
***
### GLScrollPanelScrollBar.ScrollBarTheme Property
Scroll bar theme
```csharp
public GLOFC.GL4.Controls.GLScrollBarTheme ScrollBarTheme { get; }
```
##### Property Value
[GLScrollBarTheme](GL4.Controls.GLScrollBarTheme 'GLOFC.GL4.Controls.GLScrollBarTheme')
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_ScrollBarWidth'></a>
***
### GLScrollPanelScrollBar.ScrollBarWidth Property
Scroll bar width 
```csharp
public int ScrollBarWidth { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_Add(GLOFC_GL4_Controls_GLBaseControl_bool)'></a>
***
### GLScrollPanelScrollBar.Add(GLBaseControl, bool) Method
Attach control as child of control  
```csharp
public override void Add(GLOFC.GL4.Controls.GLBaseControl other, bool atback=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_other'></a>
`other` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLScrollPanelScrollBar_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_atback'></a>
`atback` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
False, at front of Z order, True, at back
  
  
