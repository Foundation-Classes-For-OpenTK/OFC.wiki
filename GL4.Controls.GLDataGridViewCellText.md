##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCellText Class
Data grid view cell with text content  
```csharp
public class GLDataGridViewCellText : GLOFC.GL4.Controls.GLDataGridViewCellBase,
GLOFC.GL4.Controls.GLDataGridViewCell
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLDataGridViewCellBase](GLOFC_GL4_Controls_GLDataGridViewCellBase 'GLOFC.GL4.Controls.GLDataGridViewCellBase') &#129106; GLDataGridViewCellText  

Implements [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_GLDataGridViewCellText()'></a>
***
### GLDataGridViewCellText.GLDataGridViewCellText() Constructor
Default constructor
```csharp
public GLDataGridViewCellText();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_GLDataGridViewCellText(string)'></a>
***
### GLDataGridViewCellText.GLDataGridViewCellText(string) Constructor
Constructor with text
```csharp
public GLDataGridViewCellText(string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_GLDataGridViewCellText(string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_Selected'></a>
***
### GLDataGridViewCellText.Selected Property
Is Selected
```csharp
public bool Selected { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Selected](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Selected 'GLOFC.GL4.Controls.GLDataGridViewCell.Selected')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_Value'></a>
***
### GLDataGridViewCellText.Value Property
Text value
```csharp
public string Value { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)'></a>
***
### GLDataGridViewCellText.CompareTo(GLDataGridViewCell) Method
Compare cell with another and return -1 less than, 0 equal, +1 greater than other. Used during sort
```csharp
public int CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)_other'></a>
`other` [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  

Implements [CompareTo(GLDataGridViewCell)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell) 'GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)'></a>
***
### GLDataGridViewCellText.Paint(Graphics, Rectangle) Method
Call to Paint. Used internally. 
```csharp
public void Paint(System.Drawing.Graphics gr, System.Drawing.Rectangle area);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_gr'></a>
`gr` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_area'></a>
`area` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  

Implements [Paint(Graphics, Rectangle)](GLOFC_GL4_Controls_GLDataGridViewCell#GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle) 'GLOFC.GL4.Controls.GLDataGridViewCell.Paint(System.Drawing.Graphics, System.Drawing.Rectangle)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_PerformAutoSize(int)'></a>
***
### GLDataGridViewCellText.PerformAutoSize(int) Method
Call to autosize. Used internally.
```csharp
public System.Drawing.Size PerformAutoSize(int width);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellText_PerformAutoSize(int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  

Implements [PerformAutoSize(int)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int) 'GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int)')  
  
