##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLButton Class
Button control  
```csharp
public class GLButton : GLOFC.GL4.Controls.GLButtonTextBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') &#129106; GLButton  

Derived  
&#8627; [GLDataGridViewCellButton](GL4.Controls.GLDataGridViewCellButton 'GLOFC.GL4.Controls.GLDataGridViewCellButton')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLButton_GLButton()'></a>
***
### GLButton.GLButton() Constructor
Default Constructor 
```csharp
public GLButton();
```
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle)'></a>
***
### GLButton.GLButton(string, Rectangle) Constructor
Construct with name and bounds
```csharp
public GLButton(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_string)'></a>
***
### GLButton.GLButton(string, Rectangle, string) Constructor
Construct with name, bounds and text 
```csharp
public GLButton(string name, System.Drawing.Rectangle location, string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_string)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_System_Drawing_Image_bool)'></a>
***
### GLButton.GLButton(string, Rectangle, Image, bool) Constructor
Construct with name, bounds, image and stretch 
```csharp
public GLButton(string name, System.Drawing.Rectangle location, System.Drawing.Image img, bool stretch);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_System_Drawing_Image_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_System_Drawing_Image_bool)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_System_Drawing_Image_bool)_img'></a>
`img` [System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')  
  
<a name='GLOFC_GL4_Controls_GLButton_GLButton(string_System_Drawing_Rectangle_System_Drawing_Image_bool)_stretch'></a>
`stretch` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLButton_Click'></a>
***
### GLButton.Click Property
Callback when button is clicked 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl,GLOFC.GLMouseEventArgs> Click { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLButton_Return'></a>
***
### GLButton.Return Property
Callback when return is pressed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> Return { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLButton_OnClick(GLOFC_GLMouseEventArgs)'></a>
***
### GLButton.OnClick(GLMouseEventArgs) Method
Call to perform Click functionality  
```csharp
public virtual void OnClick(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLButton_OnClick(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLButton_OnReturn()'></a>
***
### GLButton.OnReturn() Method
Call to perform Return functionality  
```csharp
public virtual void OnReturn();
```
  
