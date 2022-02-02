##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLUpDownControl Class
Up down control  
```csharp
public class GLUpDownControl : GLOFC.GL4.Controls.GLButtonBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; GLUpDownControl  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLUpDownControl_GLUpDownControl()'></a>
***
### GLUpDownControl.GLUpDownControl() Constructor
Default Constructor 
```csharp
public GLUpDownControl();
```
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_GLUpDownControl(string_System_Drawing_Rectangle)'></a>
***
### GLUpDownControl.GLUpDownControl(string, Rectangle) Constructor
Constructor with name and bounds
```csharp
public GLUpDownControl(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLUpDownControl_GLUpDownControl(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_GLUpDownControl(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLUpDownControl_AutoSize'></a>
***
### GLUpDownControl.AutoSize Property
Autosize is disabled on this control 
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_Clicked'></a>
***
### GLUpDownControl.Clicked Property
Callback when clicked on. Int is direction, -1 or +1 down/up 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,int> Clicked { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_MouseSelectedColorScaling'></a>
***
### GLUpDownControl.MouseSelectedColorScaling Property
Fore color scaling when held down to show its held 
```csharp
public float MouseSelectedColorScaling { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_UpDownInitialDelay'></a>
***
### GLUpDownControl.UpDownInitialDelay Property
Initial delay in ms before auto repeat 
```csharp
public int UpDownInitialDelay { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLUpDownControl_UpDownRepeatRate'></a>
***
### GLUpDownControl.UpDownRepeatRate Property
Repeat rate in ms when held down 
```csharp
public int UpDownRepeatRate { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
