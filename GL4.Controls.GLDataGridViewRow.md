##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewRow Class
Data Grid View Row  
```csharp
public class GLDataGridViewRow
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLDataGridViewRow  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_GLDataGridViewRow()'></a>
***
### GLDataGridViewRow.GLDataGridViewRow() Constructor
Default constructor. Note DO NOT construct, use GLDataGridView.CreateRow
```csharp
public GLDataGridViewRow();
```
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_AutoSize'></a>
***
### GLDataGridViewRow.AutoSize Property
Autosize row to content
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_CellCount'></a>
***
### GLDataGridViewRow.CellCount Property
Cell count. Note cell count can be less than number of columns
```csharp
public int CellCount { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Cells'></a>
***
### GLDataGridViewRow.Cells Property
Cells assigned to row. Use AddCell to add.
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLDataGridViewCell> Cells { get; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_DefaultCellStyle'></a>
***
### GLDataGridViewRow.DefaultCellStyle Property
Default Cell Style. If not set, the default cell style will be from GLDataGridView.DefaultCellStyle 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle DefaultCellStyle { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_HeaderStyle'></a>
***
### GLDataGridViewRow.HeaderStyle Property
Header style. If not set, the default header style will be from GLDataGridView.DefaultRowHeaderStyle 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle HeaderStyle { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Height'></a>
***
### GLDataGridViewRow.Height Property
Height in pixels
```csharp
public int Height { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Index'></a>
***
### GLDataGridViewRow.Index Property
Row index 
```csharp
public int Index { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_MinimumHeight'></a>
***
### GLDataGridViewRow.MinimumHeight Property
Minimum height in pixels
```csharp
public int MinimumHeight { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Parent'></a>
***
### GLDataGridViewRow.Parent Property
Parent data grid view 
```csharp
public GLOFC.GL4.Controls.GLDataGridView Parent { get; set; }
```
##### Property Value
[GLDataGridView](GL4.Controls.GLDataGridView 'GLOFC.GL4.Controls.GLDataGridView')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Selected'></a>
***
### GLDataGridViewRow.Selected Property
Whole row selected 
```csharp
public bool Selected { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_ShowHeaderText'></a>
***
### GLDataGridViewRow.ShowHeaderText Property
Show header text enable 
```csharp
public bool ShowHeaderText { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Tag'></a>
***
### GLDataGridViewRow.Tag Property
User tag
```csharp
public object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_this_int_'></a>
***
### GLDataGridViewRow.this[int] Property
Return cell at column index.  Null if cell does not exist
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCell this[int index] { get; }
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_this_int__index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Property Value
[GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_AddCell(GLOFC_GL4_Controls_GLDataGridViewCell__)'></a>
***
### GLDataGridViewRow.AddCell(GLDataGridViewCell[]) Method
Insert cells(s). Inserted after all previous cells.
```csharp
public void AddCell(params GLOFC.GL4.Controls.GLDataGridViewCell[] celllist);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_AddCell(GLOFC_GL4_Controls_GLDataGridViewCell__)_celllist'></a>
`celllist` [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_Clear()'></a>
***
### GLDataGridViewRow.Clear() Method
Remove all cells on row 
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_RemoveCellAt(int)'></a>
***
### GLDataGridViewRow.RemoveCellAt(int) Method
Remove cell at index. True if a cell existed at that index 
```csharp
public bool RemoveCellAt(int index);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewRow_RemoveCellAt(int)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
