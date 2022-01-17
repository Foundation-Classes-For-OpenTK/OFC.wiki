#### [GLOFC](index 'index')
### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
## GLComboBox Class
Combo Box control  
```csharp
public class GLComboBox : GLOFC.GL4.Controls.GLForeDisplayBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; GLComboBox  
### Constructors
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox()'></a>
## GLComboBox.GLComboBox() Constructor
Default Constructor 
```csharp
public GLComboBox();
```
  
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle)'></a>
## GLComboBox.GLComboBox(string, Rectangle) Constructor
Construct with name, bounds
```csharp
public GLComboBox(string name, System.Drawing.Rectangle location);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)'></a>
## GLComboBox.GLComboBox(string, Rectangle, List&lt;string&gt;) Constructor
Construct with name, bounds and list of items
```csharp
public GLComboBox(string name, System.Drawing.Rectangle location, System.Collections.Generic.List<string> itms);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLComboBox_GLComboBox(string_System_Drawing_Rectangle_System_Collections_Generic_List_string_)_itms'></a>
`itms` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
  
### Properties
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowBorderColor'></a>
## GLComboBox.ArrowBorderColor Property
Scroll bar arrow button border color
```csharp
public System.Drawing.Color ArrowBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowButtonColor'></a>
## GLComboBox.ArrowButtonColor Property
Scroll bar arrow button color
```csharp
public System.Drawing.Color ArrowButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowColor'></a>
## GLComboBox.ArrowColor Property
Scroll bar arrow color
```csharp
public System.Drawing.Color ArrowColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowColorScaling'></a>
## GLComboBox.ArrowColorScaling Property
Scroll bar arrow color gradient scaling
```csharp
public float ArrowColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowDownDrawAngle'></a>
## GLComboBox.ArrowDownDrawAngle Property
Scroll bar arrow down button gradient fill draw angle
```csharp
public float ArrowDownDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ArrowUpDrawAngle'></a>
## GLComboBox.ArrowUpDrawAngle Property
Scroll bar arrow up button gradient fill draw angle
```csharp
public float ArrowUpDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DisableChangeKeys'></a>
## GLComboBox.DisableChangeKeys Property
Stop responding to up/down/left/right directly. Return will still work
```csharp
public bool DisableChangeKeys { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownBackgroundColor'></a>
## GLComboBox.DropDownBackgroundColor Property
Drop down background color 
```csharp
public System.Drawing.Color DropDownBackgroundColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownForeColor'></a>
## GLComboBox.DropDownForeColor Property
Drop down fore color 
```csharp
public System.Drawing.Color DropDownForeColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownHeightMaximum'></a>
## GLComboBox.DropDownHeightMaximum Property
Maximum drop down height
```csharp
public int DropDownHeightMaximum { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownItemSeperatorColor'></a>
## GLComboBox.DropDownItemSeperatorColor Property
Drop down seperator line color 
```csharp
public System.Drawing.Color DropDownItemSeperatorColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownSelectedItemBackColor'></a>
## GLComboBox.DropDownSelectedItemBackColor Property
Drop selected item hightlight back color 
```csharp
public System.Drawing.Color DropDownSelectedItemBackColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_DropDownStateChanged'></a>
## GLComboBox.DropDownStateChanged Property
Callback when drop down is shown (true) or rolled up (false)
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,bool> DropDownStateChanged { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLComboBox_FaceColor'></a>
## GLComboBox.FaceColor Property
Face color of combobox 
```csharp
public System.Drawing.Color FaceColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_FaceColorScaling'></a>
## GLComboBox.FaceColorScaling Property
Face color scaling 
```csharp
public float FaceColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ImageItems'></a>
## GLComboBox.ImageItems Property
Image items to show next to text 
```csharp
public System.Collections.Generic.List<System.Drawing.Image> ImageItems { get; set; }
```
#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLComboBox_InDropDown'></a>
## GLComboBox.InDropDown Property
Are we in a dop down? 
```csharp
public bool InDropDown { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLComboBox_Items'></a>
## GLComboBox.Items Property
Item list to select from
```csharp
public System.Collections.Generic.List<string> Items { get; set; }
```
#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ItemSeperators'></a>
## GLComboBox.ItemSeperators Property
List of image seperator indexes 
```csharp
public int[] ItemSeperators { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Controls_GLComboBox_MouseOverButtonColor'></a>
## GLComboBox.MouseOverButtonColor Property
Scroll bar mouse over color
```csharp
public System.Drawing.Color MouseOverButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_MouseOverColor'></a>
## GLComboBox.MouseOverColor Property
Face color mouse over color 
```csharp
public System.Drawing.Color MouseOverColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_MousePressedButtonColor'></a>
## GLComboBox.MousePressedButtonColor Property
Scroll bar mouse pressed color
```csharp
public System.Drawing.Color MousePressedButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_SelectedIndex'></a>
## GLComboBox.SelectedIndex Property
Current selected index.  Causes OnSelectedIndexChanged on set 
```csharp
public int SelectedIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLComboBox_SelectedIndexChanged'></a>
## GLComboBox.SelectedIndexChanged Property
Callback when selected item changes 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> SelectedIndexChanged { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLComboBox_SelectedIndexNoChange'></a>
## GLComboBox.SelectedIndexNoChange Property
Current selected index.  Does not cause OnSelectedIndexChanged on set 
```csharp
public int SelectedIndexNoChange { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLComboBox_SelectedItem'></a>
## GLComboBox.SelectedItem Property
Selected item.  Causes OnSelectedIndexChanged on set 
```csharp
public string SelectedItem { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLComboBox_SliderColor'></a>
## GLComboBox.SliderColor Property
Scroll bar slider color
```csharp
public System.Drawing.Color SliderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_Text'></a>
## GLComboBox.Text Property
Current selected text 
```csharp
public string Text { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ThumbBorderColor'></a>
## GLComboBox.ThumbBorderColor Property
Scroll bar thumb border color
```csharp
public System.Drawing.Color ThumbBorderColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ThumbButtonColor'></a>
## GLComboBox.ThumbButtonColor Property
Scroll bar button color
```csharp
public System.Drawing.Color ThumbButtonColor { get; set; }
```
#### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ThumbColorScaling'></a>
## GLComboBox.ThumbColorScaling Property
Scroll bar thumb color gradient scaling
```csharp
public float ThumbColorScaling { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLComboBox_ThumbDrawAngle'></a>
## GLComboBox.ThumbDrawAngle Property
Scroll bar thumb color gradient angle
```csharp
public float ThumbDrawAngle { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='GLOFC_GL4_Controls_GLComboBox_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)'></a>
## GLComboBox.IsThisOrChildOf(GLBaseControl) Method
Return if this control is us or a child of us.
```csharp
public override bool IsThisOrChildOf(GLOFC.GL4.Controls.GLBaseControl ctrl);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLComboBox_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)_ctrl'></a>
`ctrl` [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
