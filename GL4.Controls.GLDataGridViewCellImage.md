##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCellImage Class
Data grid view cell with image content  
```csharp
public class GLDataGridViewCellImage : GLOFC.GL4.Controls.GLDataGridViewCellBase,
GLOFC.GL4.Controls.GLDataGridViewCell
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLDataGridViewCellBase](GLOFC_GL4_Controls_GLDataGridViewCellBase 'GLOFC.GL4.Controls.GLDataGridViewCellBase') &#129106; GLDataGridViewCellImage  

Implements [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_GLDataGridViewCellImage()'></a>
***
### GLDataGridViewCellImage.GLDataGridViewCellImage() Constructor
Default constructor
```csharp
public GLDataGridViewCellImage();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_GLDataGridViewCellImage(System_Drawing_Image)'></a>
***
### GLDataGridViewCellImage.GLDataGridViewCellImage(Image) Constructor
Constructor with Image
```csharp
public GLDataGridViewCellImage(System.Drawing.Image t);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_GLDataGridViewCellImage(System_Drawing_Image)_t'></a>
`t` [System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Image'></a>
***
### GLDataGridViewCellImage.Image Property
Image to display 
```csharp
public System.Drawing.Image Image { get; set; }
```
##### Property Value
[System.Drawing.Image](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Image 'System.Drawing.Image')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Selected'></a>
***
### GLDataGridViewCellImage.Selected Property
Is Selected
```csharp
public bool Selected { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Selected](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Selected 'GLOFC.GL4.Controls.GLDataGridViewCell.Selected')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Size'></a>
***
### GLDataGridViewCellImage.Size Property
Size of image, allows image scaling 
```csharp
public System.Drawing.Size Size { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)'></a>
***
### GLDataGridViewCellImage.CompareTo(GLDataGridViewCell) Method
Compare cell with another and return -1 less than, 0 equal, +1 greater than other. Used during sort
```csharp
public int CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)_other'></a>
`other` [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  

Implements [CompareTo(GLDataGridViewCell)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell) 'GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)'></a>
***
### GLDataGridViewCellImage.Paint(Graphics, Rectangle) Method
Call to Paint. Used internally. 
```csharp
public void Paint(System.Drawing.Graphics gr, System.Drawing.Rectangle area);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_gr'></a>
`gr` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_area'></a>
`area` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  

Implements [Paint(Graphics, Rectangle)](GLOFC_GL4_Controls_GLDataGridViewCell#GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle) 'GLOFC.GL4.Controls.GLDataGridViewCell.Paint(System.Drawing.Graphics, System.Drawing.Rectangle)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_PerformAutoSize(int)'></a>
***
### GLDataGridViewCellImage.PerformAutoSize(int) Method
Call to autosize. Used internally.
```csharp
public System.Drawing.Size PerformAutoSize(int width);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellImage_PerformAutoSize(int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  

Implements [PerformAutoSize(int)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int) 'GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int)')  
  
