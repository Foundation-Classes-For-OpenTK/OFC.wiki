##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLCheckBox Class
Check Box control  
```csharp
public class GLCheckBox : GLOFC.GL4.Controls.GLCheckBoxBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') &#129106; [GLCheckBoxBase](GLOFC_GL4_Controls_GLCheckBoxBase 'GLOFC.GL4.Controls.GLCheckBoxBase') &#129106; GLCheckBox  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox()'></a>
***
### GLCheckBox.GLCheckBox() Constructor
Default Constructor 
```csharp
public GLCheckBox();
```
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_string)'></a>
***
### GLCheckBox.GLCheckBox(string, Rectangle, string) Constructor
Construct with name, bounds, text 
```csharp
public GLCheckBox(string name, System.Drawing.Rectangle location, string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_string)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_System_Drawing_Image_System_Drawing_Image)'></a>
***
### GLCheckBox.GLCheckBox(string, Rectangle, Image, Image) Constructor
Construct with name, bounds, image checked, image unchecked 
```csharp
public GLCheckBox(string name, System.Drawing.Rectangle location, System.Drawing.Image chk, System.Drawing.Image unchk);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_System_Drawing_Image_System_Drawing_Image)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_System_Drawing_Image_System_Drawing_Image)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_System_Drawing_Image_System_Drawing_Image)_chk'></a>
`chk` [System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_GLCheckBox(string_System_Drawing_Rectangle_System_Drawing_Image_System_Drawing_Image)_unchk'></a>
`unchk` [System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLCheckBox_Appearance'></a>
***
### GLCheckBox.Appearance Property
Check box appearance type 
```csharp
public GLOFC.GL4.Controls.GLCheckBox.CheckBoxAppearance Appearance { get; set; }
```
##### Property Value
[CheckBoxAppearance](GL4.Controls.GLCheckBox#GLOFC.GL4.Controls.GLCheckBox.CheckBoxAppearance 'GLOFC.GL4.Controls.GLCheckBox.CheckBoxAppearance')
  
<a name='GLOFC_GL4_Controls_GLCheckBox_CheckAlign'></a>
***
### GLCheckBox.CheckAlign Property
Check Box Alignment 
```csharp
public System.Drawing.ContentAlignment CheckAlign { get; set; }
```
##### Property Value
[System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')
  
<a name='GLOFC_GL4_Controls_GLCheckBox_ImageIndeterminate'></a>
***
### GLCheckBox.ImageIndeterminate Property
Image when indeterminate 
```csharp
public System.Drawing.Image ImageIndeterminate { get; set; }
```
##### Property Value
[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')
  
<a name='GLOFC_GL4_Controls_GLCheckBox_ImageUnchecked'></a>
***
### GLCheckBox.ImageUnchecked Property
Image when unchecked 
```csharp
public System.Drawing.Image ImageUnchecked { get; set; }
```
##### Property Value
[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')
  
<a name='GLOFC_GL4_Controls_GLCheckBox_TickBoxReductionRatio'></a>
***
### GLCheckBox.TickBoxReductionRatio Property
Size of tick box relative to client area 
```csharp
public float TickBoxReductionRatio { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawImage(System_Drawing_Rectangle_System_Drawing_Graphics)'></a>
***
### GLCheckBox.DrawImage(Rectangle, Graphics) Method
Image draw helper 
```csharp
protected void DrawImage(System.Drawing.Rectangle box, System.Drawing.Graphics g);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawImage(System_Drawing_Rectangle_System_Drawing_Graphics)_box'></a>
`box` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawImage(System_Drawing_Rectangle_System_Drawing_Graphics)_g'></a>
`g` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawText(System_Drawing_Rectangle_System_Drawing_Graphics_System_Drawing_StringFormat)'></a>
***
### GLCheckBox.DrawText(Rectangle, Graphics, StringFormat) Method
Text draw helper 
```csharp
protected void DrawText(System.Drawing.Rectangle box, System.Drawing.Graphics g, System.Drawing.StringFormat fmt);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawText(System_Drawing_Rectangle_System_Drawing_Graphics_System_Drawing_StringFormat)_box'></a>
`box` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawText(System_Drawing_Rectangle_System_Drawing_Graphics_System_Drawing_StringFormat)_g'></a>
`g` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_DrawText(System_Drawing_Rectangle_System_Drawing_Graphics_System_Drawing_StringFormat)_fmt'></a>
`fmt` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
  
  
<a name='GLOFC_GL4_Controls_GLCheckBox_SetDrawnBitmapUnchecked(System_Drawing_Imaging_ColorMap___float_____float)'></a>
***
### GLCheckBox.SetDrawnBitmapUnchecked(ColorMap[], float[][], float) Method
Set up a remap of color  
```csharp
public void SetDrawnBitmapUnchecked(System.Drawing.Imaging.ColorMap[] remap, float[][] colormatrix=null, float disabledscaling=0.5f);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLCheckBox_SetDrawnBitmapUnchecked(System_Drawing_Imaging_ColorMap___float_____float)_remap'></a>
`remap` [System.Drawing.Imaging.ColorMap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Imaging.ColorMap 'System.Drawing.Imaging.ColorMap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
ColorMap structure for remapping
  
<a name='GLOFC_GL4_Controls_GLCheckBox_SetDrawnBitmapUnchecked(System_Drawing_Imaging_ColorMap___float_____float)_colormatrix'></a>
`colormatrix` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Color remap matrix
  
<a name='GLOFC_GL4_Controls_GLCheckBox_SetDrawnBitmapUnchecked(System_Drawing_Imaging_ColorMap___float_____float)_disabledscaling'></a>
`disabledscaling` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Disabled scaling
  
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLCheckBox_CheckBoxAppearance'></a>
***
### GLCheckBox.CheckBoxAppearance Enum
Appearance of checkbox 
```csharp
public enum GLCheckBox.CheckBoxAppearance

```
##### Fields
<a name='GLOFC_GL4_Controls_GLCheckBox_CheckBoxAppearance_Button'></a>
`Button` 1  
Look like a button 
  
<a name='GLOFC_GL4_Controls_GLCheckBox_CheckBoxAppearance_Normal'></a>
`Normal` 0  
Normal (Square)
  
<a name='GLOFC_GL4_Controls_GLCheckBox_CheckBoxAppearance_Radio'></a>
`Radio` 2  
Radio button (Round)
  
  
