##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLFormConfigurable Class
Configurable Form, allowing simple setup of a forms content.  
Forms are autosized to content.   
They default to not being resizable. For resizable forms, turn off AutoSize after adding the form to the parent, and set Resizable or Movable properties.  
They can have a entries with AnchorType=DialogButtonLine, which autoarranges the items along a dialog line at the bottom of all other content  
```csharp
public class GLFormConfigurable : GLOFC.GL4.Controls.GLForm
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') &#129106; [GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm') &#129106; GLFormConfigurable  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GLFormConfigurable()'></a>
***
### GLFormConfigurable.GLFormConfigurable() Constructor
Default constructor 
```csharp
public GLFormConfigurable();
```
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GLFormConfigurable(string)'></a>
***
### GLFormConfigurable.GLFormConfigurable(string) Constructor
Construct with name 
```csharp
public GLFormConfigurable(string name);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GLFormConfigurable(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AnchorDialogButtonLineSpacing'></a>
***
### GLFormConfigurable.AnchorDialogButtonLineSpacing Property
For entries marked with AnchorType == DialogButtonLine, spacing between items on line
```csharp
public int AnchorDialogButtonLineSpacing { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Last'></a>
***
### GLFormConfigurable.Last Property
Get last entry 
```csharp
public GLOFC.GL4.Controls.GLFormConfigurable.Entry Last { get; }
```
##### Property Value
[Entry](GL4.Controls.GLFormConfigurable.Entry 'GLOFC.GL4.Controls.GLFormConfigurable.Entry')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(GLOFC_GL4_Controls_GLFormConfigurable_Entry)'></a>
***
### GLFormConfigurable.Add(Entry) Method
Add entry  
```csharp
public void Add(GLOFC.GL4.Controls.GLFormConfigurable.Entry e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(GLOFC_GL4_Controls_GLFormConfigurable_Entry)_e'></a>
`e` [Entry](GL4.Controls.GLFormConfigurable.Entry 'GLOFC.GL4.Controls.GLFormConfigurable.Entry')  
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(string_GLOFC_GL4_Controls_GLBaseControl_string_object)'></a>
***
### GLFormConfigurable.Add(string, GLBaseControl, string, object) Method
Add an entry with a pre-made control 
```csharp
public void Add(string name, GLOFC.GL4.Controls.GLBaseControl control, string tooltiptext=null, object tag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_control'></a>
`control` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Control, pre-made
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_tooltiptext'></a>
`tooltiptext` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tool tip text, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Add(string_GLOFC_GL4_Controls_GLBaseControl_string_object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag, may be null
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)'></a>
***
### GLFormConfigurable.AddButton(string, string, Point, string, Nullable&lt;Size&gt;, AnchorType, object) Method
Add a button 
```csharp
public void AddButton(string name, string text, System.Drawing.Point location, string tooltiptext=null, System.Nullable<System.Drawing.Size> size=null, GLOFC.GL4.Controls.GLBaseControl.AnchorType anchor=GLOFC.GL4.Controls.GLBaseControl.AnchorType.None, object tag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of control
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text for button
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_location'></a>
`location` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Location 
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_tooltiptext'></a>
`tooltiptext` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tool tip text, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_size'></a>
`size` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Size, may be null, if so 80x24
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_anchor'></a>
`anchor` [AnchorType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.AnchorType 'GLOFC.GL4.Controls.GLBaseControl.AnchorType')  
Anchor.  If its DialogButtonLine, the button is auto arranged in add order right to left along a line below all other items
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddButton(string_string_System_Drawing_Point_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType_object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag, may be null
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddCancel(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)'></a>
***
### GLFormConfigurable.AddCancel(string, string, Nullable&lt;Size&gt;, AnchorType) Method
Add a button, name of Cancel 
```csharp
public void AddCancel(string text, string tooltiptext=null, System.Nullable<System.Drawing.Size> size=null, GLOFC.GL4.Controls.GLBaseControl.AnchorType anchor=GLOFC.GL4.Controls.GLBaseControl.AnchorType.AutoPlacement);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddCancel(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text for button
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddCancel(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_tooltiptext'></a>
`tooltiptext` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tool tip text, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddCancel(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_size'></a>
`size` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Size, may be null, if so 80x24
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddCancel(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_anchor'></a>
`anchor` [AnchorType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.AnchorType 'GLOFC.GL4.Controls.GLBaseControl.AnchorType')  
Anchor.  If its DialogButtonLine, the button is auto arranged in add order right to left along a line below all other items
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddOK(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)'></a>
***
### GLFormConfigurable.AddOK(string, string, Nullable&lt;Size&gt;, AnchorType) Method
Add a button, name of OK 
```csharp
public void AddOK(string text, string tooltiptext=null, System.Nullable<System.Drawing.Size> size=null, GLOFC.GL4.Controls.GLBaseControl.AnchorType anchor=GLOFC.GL4.Controls.GLBaseControl.AnchorType.AutoPlacement);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddOK(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text for button
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddOK(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_tooltiptext'></a>
`tooltiptext` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Tool tip text, may be null
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddOK(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_size'></a>
`size` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Size, may be null, if so 80x24
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_AddOK(string_string_System_Nullable_System_Drawing_Size__GLOFC_GL4_Controls_GLBaseControl_AnchorType)_anchor'></a>
`anchor` [AnchorType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.AnchorType 'GLOFC.GL4.Controls.GLBaseControl.AnchorType')  
Anchor.  If its DialogButtonLine, the button is auto arranged in add order right to left along a line below all other items
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GetControl_T_(string)'></a>
***
### GLFormConfigurable.GetControl&lt;T&gt;(string) Method
Get control of name, as type T. If name not found, return null
```csharp
public T GetControl<T>(string name)
    where T : GLOFC.GL4.Controls.GLBaseControl;
```
##### Type parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GetControl_T_(string)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_GetControl_T_(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[T](GL4.Controls.GLFormConfigurable#GLOFC.GL4.Controls.GLFormConfigurable.GetControl.T.(string).T 'GLOFC.GL4.Controls.GLFormConfigurable.GetControl&lt;T&gt;(string).T')  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Init(System_Drawing_Point_string_object)'></a>
***
### GLFormConfigurable.Init(Point, string, object) Method
Initialise form, with position, caption and callertag (passed back in Trigger)
```csharp
public void Init(System.Drawing.Point pos, string caption, object callertag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Init(System_Drawing_Point_string_object)_pos'></a>
`pos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Init(System_Drawing_Point_string_object)_caption'></a>
`caption` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Init(System_Drawing_Point_string_object)_callertag'></a>
`callertag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_InitCentered(string_object)'></a>
***
### GLFormConfigurable.InitCentered(string, object) Method
Initialise form to centre of screen, with caption and callertag (passed back in Trigger)
```csharp
public void InitCentered(string caption, object callertag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFormConfigurable_InitCentered(string_object)_caption'></a>
`caption` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_InitCentered(string_object)_callertag'></a>
`callertag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
<a name='GLOFC_GL4_Controls_GLFormConfigurable_InstallStandardTriggers()'></a>
***
### GLFormConfigurable.InstallStandardTriggers() Method
Install standard trigger handlers for "OK" (Close, DialogResult=OK) and "Close","Escape","Cancel" (Close, DialogResult=Cancel)
```csharp
public void InstallStandardTriggers();
```
  
#### Events
<a name='GLOFC_GL4_Controls_GLFormConfigurable_Trigger'></a>
***
### GLFormConfigurable.Trigger Event
Callback, called when the user interacts with the form.  
Trigger passes: GLformConfiguratble, Entry (or null) actioning, string action, callertag   
The string action is:  
* GLButton, GLCheckBox: control name is returned when clicked or return is pressed  
* GLComboBox : control name is returned when selection made  
* GLNumberBox: "Return" if return is pressed, or "Validity:true/false" when validity changes. Entry can give you the number using Get  
* GLMultiLineTextBox: "Return" if return is pressed  
* "Escape" is the escape key is pressed  
* "Close" is the close button pressed  
```csharp
public event Trigger;
```
##### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-4 'System.Action`4')[GLFormConfigurable](GLOFC_GL4_Controls_GLFormConfigurable 'GLOFC.GL4.Controls.GLFormConfigurable')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-4 'System.Action`4')[Entry](GLOFC_GL4_Controls_GLFormConfigurable_Entry 'GLOFC.GL4.Controls.GLFormConfigurable.Entry')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-4 'System.Action`4')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-4 'System.Action`4')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-4 'System.Action`4')
  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLFormConfigurable.Entry](GL4.Controls.GLFormConfigurable.Entry 'GLOFC.GL4.Controls.GLFormConfigurable.Entry') | This is an entry, descripting one visual element on the form. These are added to the form by the Add function before Init is called<br/>ControlTypes supported are GLMultiLineTextBox, GLNumberBoxLong, GLNumberBoxDouble, GLNumberBoxFloat, GLCheckBox, GLLabel, GLDateTimePicker, GLComboBox<br/>Any other type may be added by setting the ControlType=null and setting Control manually.<br/>You always set Name, ControlType, Location, Size<br/>Other fields are specific to certain types and are set for them<br/>Tab order is in order added, unless the entry specifically overrides it.  If it does, next autotab follows on from this value. <br/> |
