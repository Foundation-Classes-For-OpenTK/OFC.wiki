##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCellStyle Class
Class to hold style of cells, either content, row or header cells.  
Styles are inherited in this manner:  
* Odd rows: GLDataGridView.DefaultCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style  
* Even rows: GLDataGridView.DefaultCellStyle - GLDataGridView.DefaultAltRowCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style  
* Column headers: GLDataGridView.DefaultColumnHeaderStyle - GLDataGridViewColumn.HeaderStyle  
* Row headers: GLDataGridView.DefaultRowHeaderStyle - GLDataGridViewRow.HeaderStyle  
```csharp
public class GLDataGridViewCellStyle
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLDataGridViewCellStyle  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_BackColor'></a>
***
### GLDataGridViewCellStyle.BackColor Property
Back color
```csharp
public System.Drawing.Color BackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_ContentAlignment'></a>
***
### GLDataGridViewCellStyle.ContentAlignment Property
Content alignment for text/images in cells/headers
```csharp
public System.Drawing.ContentAlignment ContentAlignment { get; set; }
```
##### Property Value
[System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_Font'></a>
***
### GLDataGridViewCellStyle.Font Property
Font for text in cells
```csharp
public System.Drawing.Font Font { get; set; }
```
##### Property Value
[System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_ForeColor'></a>
***
### GLDataGridViewCellStyle.ForeColor Property
Fore color 
```csharp
public System.Drawing.Color ForeColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_HighlightColor'></a>
***
### GLDataGridViewCellStyle.HighlightColor Property
Highlight color (not currently used)
```csharp
public System.Drawing.Color HighlightColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_Padding'></a>
***
### GLDataGridViewCellStyle.Padding Property
Cell padding area 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.PaddingType Padding { get; set; }
```
##### Property Value
[PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_Parent'></a>
***
### GLDataGridViewCellStyle.Parent Property
Parent style 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle Parent { get; set; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_SelectedColor'></a>
***
### GLDataGridViewCellStyle.SelectedColor Property
Selected back color 
```csharp
public System.Drawing.Color SelectedColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellStyle_TextFormat'></a>
***
### GLDataGridViewCellStyle.TextFormat Property
Text format for text in cells
```csharp
public System.Drawing.StringFormatFlags TextFormat { get; set; }
```
##### Property Value
[System.Drawing.StringFormatFlags](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormatFlags 'System.Drawing.StringFormatFlags')
  
