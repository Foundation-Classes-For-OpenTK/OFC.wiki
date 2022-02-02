##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDateTimePicker Class
A date time picker  
```csharp
public class GLDateTimePicker : GLOFC.GL4.Controls.GLForeDisplayBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; GLDateTimePicker  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDateTimePicker_GLDateTimePicker()'></a>
***
### GLDateTimePicker.GLDateTimePicker() Constructor
Default Constructor 
```csharp
public GLDateTimePicker();
```
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_GLDateTimePicker(string_System_Drawing_Rectangle_System_DateTime)'></a>
***
### GLDateTimePicker.GLDateTimePicker(string, Rectangle, DateTime) Constructor
Construct using name, bounds, date time
```csharp
public GLDateTimePicker(string name, System.Drawing.Rectangle location, System.DateTime datetime);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDateTimePicker_GLDateTimePicker(string_System_Drawing_Rectangle_System_DateTime)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_GLDateTimePicker(string_System_Drawing_Rectangle_System_DateTime)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_GLDateTimePicker(string_System_Drawing_Rectangle_System_DateTime)_datetime'></a>
`datetime` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDateTimePicker_Calendar'></a>
***
### GLDateTimePicker.Calendar Property
Calendar control, control, for theming 
```csharp
public GLOFC.GL4.Controls.GLCalendar Calendar { get; set; }
```
##### Property Value
[GLCalendar](GL4.Controls.GLCalendar 'GLOFC.GL4.Controls.GLCalendar')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_CalendarSelect'></a>
***
### GLDateTimePicker.CalendarSelect Property
Calendar select button control, for theming 
```csharp
public GLOFC.GL4.Controls.GLButton CalendarSelect { get; set; }
```
##### Property Value
[GLButton](GL4.Controls.GLButton 'GLOFC.GL4.Controls.GLButton')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_CheckBox'></a>
***
### GLDateTimePicker.CheckBox Property
Checkbox control, for theming 
```csharp
public GLOFC.GL4.Controls.GLCheckBox CheckBox { get; set; }
```
##### Property Value
[GLCheckBox](GL4.Controls.GLCheckBox 'GLOFC.GL4.Controls.GLCheckBox')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_CheckChanged'></a>
***
### GLDateTimePicker.CheckChanged Property
Callback on check selection changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> CheckChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_Checked'></a>
***
### GLDateTimePicker.Checked Property
Is checked? 
```csharp
public bool Checked { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_Culture'></a>
***
### GLDateTimePicker.Culture Property
Culture of calendar. Default is CurrentCulture 
```csharp
public System.Globalization.CultureInfo Culture { get; set; }
```
##### Property Value
[System.Globalization.CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Globalization.CultureInfo 'System.Globalization.CultureInfo')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_CustomFormat'></a>
***
### GLDateTimePicker.CustomFormat Property
Set custom format, or returns current format   
           See <href>https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings</href> for formats of date, time etc
```csharp
public string CustomFormat { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DropDownStateChanged'></a>
***
### GLDateTimePicker.DropDownStateChanged Property
Callback when drop down state changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,bool> DropDownStateChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_Format'></a>
***
### GLDateTimePicker.Format Property
Set format to enumeration 
```csharp
public GLOFC.GL4.Controls.GLDateTimePicker.DateTimePickerFormat Format { get; set; }
```
##### Property Value
[DateTimePickerFormat](GL4.Controls.GLDateTimePicker#GLOFC.GL4.Controls.GLDateTimePicker.DateTimePickerFormat 'GLOFC.GL4.Controls.GLDateTimePicker.DateTimePickerFormat')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_InCalendar'></a>
***
### GLDateTimePicker.InCalendar Property
In Calandar? 
```csharp
public bool InCalendar { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_SelectedColor'></a>
***
### GLDateTimePicker.SelectedColor Property
Selected back color of item being edited
```csharp
public System.Drawing.Color SelectedColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_ShowCalendar'></a>
***
### GLDateTimePicker.ShowCalendar Property
Show calendar and allow calendar to pop out
```csharp
public bool ShowCalendar { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_ShowCheckBox'></a>
***
### GLDateTimePicker.ShowCheckBox Property
Show check box 
```csharp
public bool ShowCheckBox { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_ShowUpDown'></a>
***
### GLDateTimePicker.ShowUpDown Property
Show up/down button 
```csharp
public bool ShowUpDown { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_UpDown'></a>
***
### GLDateTimePicker.UpDown Property
Up down control, for theming 
```csharp
public GLOFC.GL4.Controls.GLUpDownControl UpDown { get; set; }
```
##### Property Value
[GLUpDownControl](GL4.Controls.GLUpDownControl 'GLOFC.GL4.Controls.GLUpDownControl')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_Value'></a>
***
### GLDateTimePicker.Value Property
Date time value 
```csharp
public System.DateTime Value { get; set; }
```
##### Property Value
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_ValueChanged'></a>
***
### GLDateTimePicker.ValueChanged Property
Callback when value changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> ValueChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDateTimePicker_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLDateTimePicker.IsThisOrChildOf(GLBaseControl) Method
Return if this control is us or a child of us.
```csharp
public override bool IsThisOrChildOf(GLOFC.GL4.Controls.GLBaseControl ctrl);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDateTimePicker_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)_ctrl'></a>
`ctrl` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_OnGlobalMouseClick(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLMouseEventArgs)'></a>
***
### GLDateTimePicker.OnGlobalMouseClick(GLBaseControl, GLMouseEventArgs) Method
Called when an control has been clicked, indicating control and mouse arguments  
            Only active on GLControlDisplay
```csharp
protected override void OnGlobalMouseClick(GLOFC.GL4.Controls.GLBaseControl ctrl, GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDateTimePicker_OnGlobalMouseClick(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLMouseEventArgs)_ctrl'></a>
`ctrl` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_OnGlobalMouseClick(GLOFC_GL4_Controls_GLBaseControl_GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DateTimePickerFormat'></a>
***
### GLDateTimePicker.DateTimePickerFormat Enum
Picker format
```csharp
public enum GLDateTimePicker.DateTimePickerFormat

```
##### Fields
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DateTimePickerFormat_Custom'></a>
`Custom` 8  
In Custom mode
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DateTimePickerFormat_Long'></a>
`Long` 1  
Long date and time 
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DateTimePickerFormat_Short'></a>
`Short` 2  
Short date and time
  
<a name='GLOFC_GL4_Controls_GLDateTimePicker_DateTimePickerFormat_Time'></a>
`Time` 4  
Time 
  
  
