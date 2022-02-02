##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLCalendar Class
A calendar control, single date selection  
```csharp
public class GLCalendar : GLOFC.GL4.Controls.GLButtonBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; GLCalendar  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLCalendar_GLCalendar()'></a>
***
### GLCalendar.GLCalendar() Constructor
Default Constructor 
```csharp
public GLCalendar();
```
  
<a name='GLOFC_GL4_Controls_GLCalendar_GLCalendar(string_System_Drawing_Rectangle)'></a>
***
### GLCalendar.GLCalendar(string, Rectangle) Constructor
Construct with name and bounds 
```csharp
public GLCalendar(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCalendar_GLCalendar(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLCalendar_GLCalendar(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLCalendar_ButLeft'></a>
***
### GLCalendar.ButLeft Property
The left calendar button, for theming purposes 
```csharp
public GLOFC.GL4.Controls.GLButton ButLeft { get; set; }
```
##### Property Value
[GLButton](GL4.Controls.GLButton 'GLOFC.GL4.Controls.GLButton')
  
<a name='GLOFC_GL4_Controls_GLCalendar_ButRight'></a>
***
### GLCalendar.ButRight Property
The right calendar button, for theming purposes 
```csharp
public GLOFC.GL4.Controls.GLButton ButRight { get; set; }
```
##### Property Value
[GLButton](GL4.Controls.GLButton 'GLOFC.GL4.Controls.GLButton')
  
<a name='GLOFC_GL4_Controls_GLCalendar_Culture'></a>
***
### GLCalendar.Culture Property
Culture of calendar. Default is CurrentCulture 
```csharp
public System.Globalization.CultureInfo Culture { get; set; }
```
##### Property Value
[System.Globalization.CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Globalization.CultureInfo 'System.Globalization.CultureInfo')
  
<a name='GLOFC_GL4_Controls_GLCalendar_OtherKeyPressed'></a>
***
### GLCalendar.OtherKeyPressed Property
Callback when an unrecognised key is pressed
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLKeyEventArgs> OtherKeyPressed { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLCalendar_Value'></a>
***
### GLCalendar.Value Property
Date value selected. Default is local date 
```csharp
public System.DateTime Value { get; set; }
```
##### Property Value
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')
  
<a name='GLOFC_GL4_Controls_GLCalendar_ValueChanged'></a>
***
### GLCalendar.ValueChanged Property
Callback when value has changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> ValueChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
