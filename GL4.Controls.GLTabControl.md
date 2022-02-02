##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLTabControl Class
Tab Control  
```csharp
public class GLTabControl : GLOFC.GL4.Controls.GLForeDisplayBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; GLTabControl  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLTabControl_GLTabControl()'></a>
***
### GLTabControl.GLTabControl() Constructor
Default Constructor 
```csharp
public GLTabControl();
```
  
<a name='GLOFC_GL4_Controls_GLTabControl_GLTabControl(string_System_Drawing_Rectangle)'></a>
***
### GLTabControl.GLTabControl(string, Rectangle) Constructor
Construct with name and bounds 
```csharp
public GLTabControl(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTabControl_GLTabControl(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLTabControl_GLTabControl(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLTabControl_AutoSize'></a>
***
### GLTabControl.AutoSize Property
Disable autosize, not supported
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLTabControl_BackDisabledScaling'></a>
***
### GLTabControl.BackDisabledScaling Property
Gradient scaling for background of control (color is BackColor) 
```csharp
public float BackDisabledScaling { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLTabControl_SelectedTab'></a>
***
### GLTabControl.SelectedTab Property
The selected tab index. -1 means no page is selected 
```csharp
public int SelectedTab { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabColorScaling'></a>
***
### GLTabControl.TabColorScaling Property
Gradient scaling factor to tabs
```csharp
public float TabColorScaling { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabControlBorderColor'></a>
***
### GLTabControl.TabControlBorderColor Property
Tab edges border color 
```csharp
public System.Drawing.Color TabControlBorderColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabMouseOverColor'></a>
***
### GLTabControl.TabMouseOverColor Property
Mouse over tab color 
```csharp
public System.Drawing.Color TabMouseOverColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabNotSelectedColor'></a>
***
### GLTabControl.TabNotSelectedColor Property
Tab not selected back color
```csharp
public System.Drawing.Color TabNotSelectedColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabSelectedColor'></a>
***
### GLTabControl.TabSelectedColor Property
Tab selected back color (ForeColor is selected fore color)
```csharp
public System.Drawing.Color TabSelectedColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TabStyle'></a>
***
### GLTabControl.TabStyle Property
The tab style to use. Default is TabStyleSquare. Also available are TabStyleRoundedEdge and TabStyleAngled 
```csharp
public GLOFC.GL4.Controls.TabStyleCustom TabStyle { get; set; }
```
##### Property Value
[GLOFC.GL4.Controls.TabStyleCustom](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.Controls.TabStyleCustom 'GLOFC.GL4.Controls.TabStyleCustom')
  
<a name='GLOFC_GL4_Controls_GLTabControl_TextNotSelectedColor'></a>
***
### GLTabControl.TextNotSelectedColor Property
Text not selected fore color
```csharp
public System.Drawing.Color TextNotSelectedColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLTabControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)'></a>
***
### GLTabControl.Add(GLBaseControl, bool) Method
Attach control as child of control  
```csharp
public override void Add(GLOFC.GL4.Controls.GLBaseControl other, bool atback=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTabControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_other'></a>
`other` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLTabControl_Add(GLOFC_GL4_Controls_GLBaseControl_bool)_atback'></a>
`atback` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
False, at front of Z order, True, at back
  
  
