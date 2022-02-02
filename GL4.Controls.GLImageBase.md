##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLImageBase Class
Image Base class  
```csharp
public abstract class GLImageBase : GLOFC.GL4.Controls.GLBaseControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLImageBase  

Derived  
&#8627; [GLButtonBase](GL4.Controls.GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase')  
&#8627; [GLImage](GL4.Controls.GLImage 'GLOFC.GL4.Controls.GLImage')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLImageBase_GLImageBase(string_System_Drawing_Rectangle)'></a>
***
### GLImageBase.GLImageBase(string, Rectangle) Constructor
Create an image with this name and bounds 
```csharp
public GLImageBase(string name, System.Drawing.Rectangle window);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLImageBase_GLImageBase(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLImageBase_GLImageBase(string_System_Drawing_Rectangle)_window'></a>
`window` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLImageBase_BackDisabledScaling'></a>
***
### GLImageBase.BackDisabledScaling Property
What colour brightness scaling to apply to back color if the control is disabled 
```csharp
public float BackDisabledScaling { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLImageBase_ForeDisabledScaling'></a>
***
### GLImageBase.ForeDisabledScaling Property
What colour brightness scaling to apply to fore color if the control is disabled
```csharp
public float ForeDisabledScaling { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLImageBase_Image'></a>
***
### GLImageBase.Image Property
Image to display.
```csharp
public System.Drawing.Image Image { get; set; }
```
##### Property Value
[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')
  
<a name='GLOFC_GL4_Controls_GLImageBase_ImageAlign'></a>
***
### GLImageBase.ImageAlign Property
Image align within control 
```csharp
public System.Drawing.ContentAlignment ImageAlign { get; set; }
```
##### Property Value
[System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')
  
<a name='GLOFC_GL4_Controls_GLImageBase_ImageStretch'></a>
***
### GLImageBase.ImageStretch Property
If to stretch the image to the control size 
```csharp
public bool ImageStretch { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLImageBase_Dispose()'></a>
***
### GLImageBase.Dispose() Method
Dispose of control 
```csharp
public override void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Controls_GLImageBase_SetDrawnBitmapRemapTable(System_Drawing_Imaging_ColorMap___float_____float)'></a>
***
### GLImageBase.SetDrawnBitmapRemapTable(ColorMap[], float[][], float) Method
Set up a remap of color  
```csharp
public void SetDrawnBitmapRemapTable(System.Drawing.Imaging.ColorMap[] remap, float[][] colormatrix=null, float disabledscaling=0.5f);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLImageBase_SetDrawnBitmapRemapTable(System_Drawing_Imaging_ColorMap___float_____float)_remap'></a>
`remap` [System.Drawing.Imaging.ColorMap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Imaging.ColorMap 'System.Drawing.Imaging.ColorMap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
ColorMap structure for remapping
  
<a name='GLOFC_GL4_Controls_GLImageBase_SetDrawnBitmapRemapTable(System_Drawing_Imaging_ColorMap___float_____float)_colormatrix'></a>
`colormatrix` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Color remap matrix
  
<a name='GLOFC_GL4_Controls_GLImageBase_SetDrawnBitmapRemapTable(System_Drawing_Imaging_ColorMap___float_____float)_disabledscaling'></a>
`disabledscaling` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Disabled scaling
  
  
