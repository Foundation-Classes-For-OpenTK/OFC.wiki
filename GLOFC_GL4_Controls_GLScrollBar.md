#### [GLOFC](index 'index')
### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
## GLScrollBar Class
Scroll bar control, horizontal or vertical  
```csharp
public class GLScrollBar : GLOFC.GL4.Controls.GLBaseControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLScrollBar  

Derived  
&#8627; [GLHorizontalScrollBar](GLOFC_GL4_Controls_GLHorizontalScrollBar 'GLOFC.GL4.Controls.GLHorizontalScrollBar')  
&#8627; [GLVerticalScrollBar](GLOFC_GL4_Controls_GLVerticalScrollBar 'GLOFC.GL4.Controls.GLVerticalScrollBar')  
### Constructors
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string)'></a>
## GLScrollBar.GLScrollBar(string) Constructor
Default Constructor
```csharp
public GLScrollBar(string name="SB?");
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string_System_Drawing_Rectangle_int_int)'></a>
## GLScrollBar.GLScrollBar(string, Rectangle, int, int) Constructor
Constructor with name, bounds, scroll bar min and max
```csharp
public GLScrollBar(string name, System.Drawing.Rectangle pos, int min, int max);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string_System_Drawing_Rectangle_int_int)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string_System_Drawing_Rectangle_int_int)_pos'></a>
`pos` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string_System_Drawing_Rectangle_int_int)_min'></a>
`min` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_GLScrollBar(string_System_Drawing_Rectangle_int_int)_max'></a>
`max` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
### Properties
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowBorderColor'></a>
## GLScrollBar.ArrowBorderColor Property
Scroll bar arrow button border color
```csharp
public System.Drawing.Color ArrowBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowButtonColor'></a>
## GLScrollBar.ArrowButtonColor Property
Scroll bar arrow button color
```csharp
public System.Drawing.Color ArrowButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowColor'></a>
## GLScrollBar.ArrowColor Property
Scroll bar arrow color
```csharp
public System.Drawing.Color ArrowColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowColorScaling'></a>
## GLScrollBar.ArrowColorScaling Property
Scroll bar arrow color gradient scaling
```csharp
public float ArrowColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowDownDrawAngle'></a>
## GLScrollBar.ArrowDownDrawAngle Property
Scroll bar arrow down button gradient fill draw angle
```csharp
public float ArrowDownDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ArrowUpDrawAngle'></a>
## GLScrollBar.ArrowUpDrawAngle Property
Scroll bar arrow up button gradient fill draw angle
```csharp
public float ArrowUpDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_AutoSize'></a>
## GLScrollBar.AutoSize Property
Disable autosize 
```csharp
public bool AutoSize { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_HorizontalScroll'></a>
## GLScrollBar.HorizontalScroll Property
Is the scroll bar in horizonal mode? 
```csharp
public bool HorizontalScroll { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_IsScrollBarOn'></a>
## GLScrollBar.IsScrollBarOn Property
Show if scroll bar is on 
```csharp
public bool IsScrollBarOn { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_LargeChange'></a>
## GLScrollBar.LargeChange Property
Amount clicking on the slider moves up or down, and defines the size of the page in effect.  
```csharp
public int LargeChange { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_Maximum'></a>
## GLScrollBar.Maximum Property
Maximum 
```csharp
public int Maximum { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_Minimum'></a>
## GLScrollBar.Minimum Property
Minimum 
```csharp
public int Minimum { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_MouseOverButtonColor'></a>
## GLScrollBar.MouseOverButtonColor Property
Scroll bar mouse over color
```csharp
public System.Drawing.Color MouseOverButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_MousePressedButtonColor'></a>
## GLScrollBar.MousePressedButtonColor Property
Scroll bar mouse pressed color
```csharp
public System.Drawing.Color MousePressedButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_Scroll'></a>
## GLScrollBar.Scroll Property
Callback when scroll bar is moved 
```csharp
public System.Action<GLOFC.GL4.Controls.GLScrollBar,GLOFC.GL4.Controls.GLScrollBar.ScrollEventArgs> Scroll { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLScrollBar](GLOFC_GL4_Controls_GLScrollBar 'GLOFC.GL4.Controls.GLScrollBar')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[ScrollEventArgs](GLOFC_GL4_Controls_GLScrollBar#GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs 'GLOFC.GL4.Controls.GLScrollBar.ScrollEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_SliderColor'></a>
## GLScrollBar.SliderColor Property
Scroll bar slider color 
```csharp
public System.Drawing.Color SliderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_SmallChange'></a>
## GLScrollBar.SmallChange Property
Amount the up or down buttons apply 
```csharp
public int SmallChange { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ThumbBorderColor'></a>
## GLScrollBar.ThumbBorderColor Property
Scroll bar thumb border color
```csharp
public System.Drawing.Color ThumbBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ThumbButtonColor'></a>
## GLScrollBar.ThumbButtonColor Property
Scroll bar thumb button color
```csharp
public System.Drawing.Color ThumbButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ThumbColorScaling'></a>
## GLScrollBar.ThumbColorScaling Property
Scroll bar thumb color gradient scaling
```csharp
public float ThumbColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ThumbDrawAngle'></a>
## GLScrollBar.ThumbDrawAngle Property
Scroll bar thumb color gradient angle
```csharp
public float ThumbDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_Value'></a>
## GLScrollBar.Value Property
Return of set the scroll value 
```csharp
public int Value { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ValueLimited'></a>
## GLScrollBar.ValueLimited Property
Return or set the scroll value, limited to user range
```csharp
public int ValueLimited { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Methods
<a name='GLOFC_GL4_Controls_GLScrollBar_SetValueMaximumLargeChange(int_int_int)'></a>
## GLScrollBar.SetValueMaximumLargeChange(int, int, int) Method
Set values for value, maximum and large change in one call
```csharp
public void SetValueMaximumLargeChange(int v, int m, int lc);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLScrollBar_SetValueMaximumLargeChange(int_int_int)_v'></a>
`v` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_SetValueMaximumLargeChange(int_int_int)_m'></a>
`m` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_SetValueMaximumLargeChange(int_int_int)_lc'></a>
`lc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
### Structs
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs'></a>
## GLScrollBar.ScrollEventArgs Struct
Scroll event argument  
```csharp
public struct GLScrollBar.ScrollEventArgs
```
### Constructors
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs_ScrollEventArgs(int_int)'></a>
## GLScrollBar.ScrollEventArgs.ScrollEventArgs(int, int) Constructor
Constructor 
```csharp
public ScrollEventArgs(int oldv, int newv);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs_ScrollEventArgs(int_int)_oldv'></a>
`oldv` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs_ScrollEventArgs(int_int)_newv'></a>
`newv` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
### Properties
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs_NewValue'></a>
## GLScrollBar.ScrollEventArgs.NewValue Property
New value of scroll 
```csharp
public int NewValue { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollBar_ScrollEventArgs_OldValue'></a>
## GLScrollBar.ScrollEventArgs.OldValue Property
Old value of scroll 
```csharp
public readonly int OldValue { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
  
