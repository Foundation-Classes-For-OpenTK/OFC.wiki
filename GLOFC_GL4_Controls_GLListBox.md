#### [GLOFC](index 'index')
### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
## GLListBox Class
List box control  
```csharp
public class GLListBox : GLOFC.GL4.Controls.GLForeDisplayBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; GLListBox  
### Constructors
<a name='GLOFC_GL4_Controls_GLListBox_GLListBox()'></a>
## GLListBox.GLListBox() Constructor
Default Constructor 
```csharp
public GLListBox();
```
  
<a name='GLOFC_GL4_Controls_GLListBox_GLListBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)'></a>
## GLListBox.GLListBox(string, Rectangle, List&lt;string&gt;) Constructor
Construct with name, bounds and items 
```csharp
public GLListBox(string n, System.Drawing.Rectangle pos, System.Collections.Generic.List<string> texts);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLListBox_GLListBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_n'></a>
`n` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLListBox_GLListBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_pos'></a>
`pos` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLListBox_GLListBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_texts'></a>
`texts` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
  
### Properties
<a name='GLOFC_GL4_Controls_GLListBox_ArrowBorderColor'></a>
## GLListBox.ArrowBorderColor Property
Scroll bar arrow button border color
```csharp
public System.Drawing.Color ArrowBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ArrowButtonColor'></a>
## GLListBox.ArrowButtonColor Property
Scroll bar arrow button color
```csharp
public System.Drawing.Color ArrowButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ArrowColor'></a>
## GLListBox.ArrowColor Property
Scroll bar arrow color
```csharp
public System.Drawing.Color ArrowColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ArrowColorScaling'></a>
## GLListBox.ArrowColorScaling Property
Scroll bar arrow color gradient scaling
```csharp
public float ArrowColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLListBox_ArrowDownDrawAngle'></a>
## GLListBox.ArrowDownDrawAngle Property
Scroll bar arrow down button gradient fill draw angle
```csharp
public float ArrowDownDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLListBox_ArrowUpDrawAngle'></a>
## GLListBox.ArrowUpDrawAngle Property
Scroll bar arrow up button gradient fill draw angle
```csharp
public float ArrowUpDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLListBox_DisplayableItems'></a>
## GLListBox.DisplayableItems Property
Number of items that can fit within box. Not valid until layout has occurred
```csharp
public int DisplayableItems { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_DropDownHeightMaximum'></a>
## GLListBox.DropDownHeightMaximum Property
Maximum height of list box allowed when autosizing 
```csharp
public int DropDownHeightMaximum { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_FitImagesToItemHeight'></a>
## GLListBox.FitImagesToItemHeight Property
If set, images are scaled to ItemHeight. Else image size determines item height
```csharp
public bool FitImagesToItemHeight { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLListBox_FitToItemsHeight'></a>
## GLListBox.FitToItemsHeight Property
If set, the box is sized to show exactly the right number of lines. No half lines are shown 
```csharp
public bool FitToItemsHeight { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLListBox_FocusIndex'></a>
## GLListBox.FocusIndex Property
The item focused, or -1. Set to -1 to turn off focus
```csharp
public int FocusIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_HighlightSelectedItem'></a>
## GLListBox.HighlightSelectedItem Property
Show highlight on selected item 
```csharp
public bool HighlightSelectedItem { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLListBox_ImageItems'></a>
## GLListBox.ImageItems Property
List of images. May be shorted then Items 
```csharp
public System.Collections.Generic.List<System.Drawing.Image> ImageItems { get; set; }
```
#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLListBox_Items'></a>
## GLListBox.Items Property
List of items 
```csharp
public System.Collections.Generic.List<string> Items { get; set; }
```
#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLListBox_ItemSeperatorColor'></a>
## GLListBox.ItemSeperatorColor Property
Item line seperator color
```csharp
public System.Drawing.Color ItemSeperatorColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ItemSeperators'></a>
## GLListBox.ItemSeperators Property
List of indexes where item separators should be placed after specific item number
```csharp
public int[] ItemSeperators { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Controls_GLListBox_MouseOverButtonColor'></a>
## GLListBox.MouseOverButtonColor Property
Scroll bar mouse over color
```csharp
public System.Drawing.Color MouseOverButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_MouseOverColor'></a>
## GLListBox.MouseOverColor Property
Mouse over color 
```csharp
public System.Drawing.Color MouseOverColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_MousePressedButtonColor'></a>
## GLListBox.MousePressedButtonColor Property
Scroll bar mouse pressed color
```csharp
public System.Drawing.Color MousePressedButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_OtherKeyPressed'></a>
## GLListBox.OtherKeyPressed Property
Callback when another key is pressed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLKeyEventArgs> OtherKeyPressed { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLListBox_ScrollBarWidth'></a>
## GLListBox.ScrollBarWidth Property
Get scroll bar width 
```csharp
public int ScrollBarWidth { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedIndex'></a>
## GLListBox.SelectedIndex Property
Selected index. -1 if none selected. On set, calls SelectedIndexChanged 
```csharp
public int SelectedIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedIndexChanged'></a>
## GLListBox.SelectedIndexChanged Property
Callback when selected index is changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,int> SelectedIndexChanged { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedIndexNoChange'></a>
## GLListBox.SelectedIndexNoChange Property
Selected index. -1 if none selected. On set, does not fire SelectedIndexChanged 
```csharp
public int SelectedIndexNoChange { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedItem'></a>
## GLListBox.SelectedItem Property
Selected item, null if none. On set, calls SelectedIndexChanged. Set is case sensitive
```csharp
public string SelectedItem { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedItemBackColor'></a>
## GLListBox.SelectedItemBackColor Property
Selected item background color
```csharp
public System.Drawing.Color SelectedItemBackColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectedItemNoChange'></a>
## GLListBox.SelectedItemNoChange Property
Selected item, null if none. On set, does not call SelectedIndexChanged. Set is case sensitive
```csharp
public string SelectedItemNoChange { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLListBox_ShowFocusBox'></a>
## GLListBox.ShowFocusBox Property
Show focus box around control 
```csharp
public bool ShowFocusBox { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLListBox_ShowFocusHighlight'></a>
## GLListBox.ShowFocusHighlight Property
Show focus box around item instead of highlight 
```csharp
public bool ShowFocusHighlight { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLListBox_SliderColor'></a>
## GLListBox.SliderColor Property
Scroll bar slider color
```csharp
public System.Drawing.Color SliderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_Text'></a>
## GLListBox.Text Property
Return selected item text or null if not selected. On set, does not call SelectedIndexChanged. Set is case sensitive 
```csharp
public string Text { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLListBox_ThumbBorderColor'></a>
## GLListBox.ThumbBorderColor Property
Scroll bar thumb border color
```csharp
public System.Drawing.Color ThumbBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ThumbButtonColor'></a>
## GLListBox.ThumbButtonColor Property
Scroll bar thumb button color
```csharp
public System.Drawing.Color ThumbButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLListBox_ThumbColorScaling'></a>
## GLListBox.ThumbColorScaling Property
Scroll bar thumb color gradient scaling
```csharp
public float ThumbColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLListBox_ThumbDrawAngle'></a>
## GLListBox.ThumbDrawAngle Property
Scroll bar thumb color gradient angle
```csharp
public float ThumbDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='GLOFC_GL4_Controls_GLListBox_FocusDown(int)'></a>
## GLListBox.FocusDown(int) Method
Move focus down this amount 
```csharp
public bool FocusDown(int count=1);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLListBox_FocusDown(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLListBox_FocusUp(int)'></a>
## GLListBox.FocusUp(int) Method
Move focus up this amount 
```csharp
public bool FocusUp(int count=1);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLListBox_FocusUp(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLListBox_SelectCurrentFocus()'></a>
## GLListBox.SelectCurrentFocus() Method
Select current focus. Calls SelectedIndexChange if focus index is set
```csharp
public void SelectCurrentFocus();
```
  
