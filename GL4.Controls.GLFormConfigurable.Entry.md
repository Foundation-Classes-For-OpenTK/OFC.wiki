##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls').[GLFormConfigurable](GLOFC_GL4_Controls_GLFormConfigurable 'GLOFC.GL4.Controls.GLFormConfigurable')
***
### GLFormConfigurable.Entry Class
This is an entry, descripting one visual element on the form. These are added to the form by the Add function before Init is called  
ControlTypes supported are GLMultiLineTextBox, GLNumberBoxLong, GLNumberBoxDouble, GLNumberBoxFloat, GLCheckBox, GLLabel, GLDateTimePicker, GLComboBox  
Any other type may be added by setting the ControlType=null and setting Control manually.  
You always set Name, ControlType, Location, Size  
Other fields are specific to certain types and are set for them  
Tab order is in order added, unless the entry specifically overrides it.  If it does, next autotab follows on from this value.   
```csharp
public class GLFormConfigurable.Entry
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Entry  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_GLOFC_GL4_Controls_GLBaseControl_string_object)'></a>
***
### GLFormConfigurable.Entry.Entry(string, GLBaseControl, string, object) Constructor
Create an entry by giving control 
```csharp
public Entry(string name, GLOFC.GL4.Controls.GLBaseControl control, string tooltip=null, object tag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_control'></a>
`control` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Control, already made
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_tooltip'></a>
`tooltip` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tooltip, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)'></a>
***
### GLFormConfigurable.Entry.Entry(string, string, Point, Size, string, string[], object) Constructor
Create a combo box entry 
```csharp
public Entry(string name, string text, System.Drawing.Point location, System.Drawing.Size size, string tooltip, string[] comboitems, object tag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Value of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_location'></a>
`location` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Location
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Size
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_tooltip'></a>
`tooltip` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tooltip, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_comboitems'></a>
`comboitems` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of combo box items
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_string_System_Drawing_Point_System_Drawing_Size_string_string___object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)'></a>
***
### GLFormConfigurable.Entry.Entry(string, Type, string, Point, Size, string, object) Constructor
Create an entry by type. 
```csharp
public Entry(string name, System.Type typeofcontrol, string text, System.Drawing.Point location, System.Drawing.Size size, string tooltip=null, object tag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_typeofcontrol'></a>
`typeofcontrol` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
Control type
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Value of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_location'></a>
`location` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Location
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Size
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_tooltip'></a>
`tooltip` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tooltip, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Entry(string_System_Type_string_System_Drawing_Point_System_Drawing_Size_string_object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Anchor'></a>
***
### GLFormConfigurable.Entry.Anchor Field
Anchor type. If the entry has AnchorType == DialogButtonLine, they are auto arranged in add order right to left along a line below all other items
```csharp
public AnchorType Anchor;
```
##### Field Value
[AnchorType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.AnchorType 'GLOFC.GL4.Controls.GLBaseControl.AnchorType')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_AutoSize'></a>
***
### GLFormConfigurable.Entry.AutoSize Field
Autosize the entry 
```csharp
public bool AutoSize;
```
##### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Checked'></a>
***
### GLFormConfigurable.Entry.Checked Field
Check state for checkbox
```csharp
public bool Checked;
```
##### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_ClearOnFirstChar'></a>
***
### GLFormConfigurable.Entry.ClearOnFirstChar Field
For textbox's, clear on first character
```csharp
public bool ClearOnFirstChar;
```
##### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_ComboBoxItems'></a>
***
### GLFormConfigurable.Entry.ComboBoxItems Field
For combobox, item list 
```csharp
public string[] ComboBoxItems;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Control'></a>
***
### GLFormConfigurable.Entry.Control Field
Control for entry. Normally null, as ControlType describes entry, but can be set for custom control types   
           If set, properties not applied are Name, Location, Size, Anchor and Autosize.  
           
```csharp
public GLBaseControl Control;
```
##### Field Value
[GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_ControlType'></a>
***
### GLFormConfigurable.Entry.ControlType Field
Control Type, or null to indicate Control is set
```csharp
public Type ControlType;
```
##### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_CustomDateFormat'></a>
***
### GLFormConfigurable.Entry.CustomDateFormat Field
For DateTimePicker, date format 
```csharp
public string CustomDateFormat;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Location'></a>
***
### GLFormConfigurable.Entry.Location Field
Location 
```csharp
public Point Location;
```
##### Field Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Name'></a>
***
### GLFormConfigurable.Entry.Name Field
Control Name 
```csharp
public string Name;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_NumberBoxDoubleMaximum'></a>
***
### GLFormConfigurable.Entry.NumberBoxDoubleMaximum Field
For GLNumberBoxDouble/Float, maximum value
```csharp
public double NumberBoxDoubleMaximum;
```
##### Field Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_NumberBoxDoubleMinimum'></a>
***
### GLFormConfigurable.Entry.NumberBoxDoubleMinimum Field
For GLNumberBoxDouble/Float, minimum value
```csharp
public double NumberBoxDoubleMinimum;
```
##### Field Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_NumberBoxFormat'></a>
***
### GLFormConfigurable.Entry.NumberBoxFormat Field
For GLNumberBox.. , number format
```csharp
public string NumberBoxFormat;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_NumberBoxLongMaximum'></a>
***
### GLFormConfigurable.Entry.NumberBoxLongMaximum Field
For GLNumberBoxLong, maximum value
```csharp
public long NumberBoxLongMaximum;
```
##### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_NumberBoxLongMinimum'></a>
***
### GLFormConfigurable.Entry.NumberBoxLongMinimum Field
For GLNumberBoxLong, minimum value
```csharp
public long NumberBoxLongMinimum;
```
##### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_ReadOnly'></a>
***
### GLFormConfigurable.Entry.ReadOnly Field
For GLMultiLineTextBox (+derivates) read only state 
```csharp
public bool ReadOnly;
```
##### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Size'></a>
***
### GLFormConfigurable.Entry.Size Field
Size  
```csharp
public Size Size;
```
##### Field Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_TabOrder'></a>
***
### GLFormConfigurable.Entry.TabOrder Field
Tab order 
```csharp
public int TabOrder;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Tag'></a>
***
### GLFormConfigurable.Entry.Tag Field
User Tag
```csharp
public object Tag;
```
##### Field Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_Text'></a>
***
### GLFormConfigurable.Entry.Text Field
Text of control, GLButton, GLComboBox, GLMultiLineTextBox (+derivates), GLLabel, GLDateTimePicker 
```csharp
public string Text;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_TextAlign'></a>
***
### GLFormConfigurable.Entry.TextAlign Field
For GLLabel, GLButton, GLComboBox: text alignment
```csharp
public Nullable<ContentAlignment> TextAlign;
```
##### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Entry_ToolTip'></a>
***
### GLFormConfigurable.Entry.ToolTip Field
Tooltip text, can be null
```csharp
public string ToolTip;
```
##### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
