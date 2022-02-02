##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewColumn Class
Data Grid View column  
```csharp
public class GLDataGridViewColumn
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLDataGridViewColumn  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_GLDataGridViewColumn()'></a>
***
### GLDataGridViewColumn.GLDataGridViewColumn() Constructor
Default constructor. Note DO NOT construct, use GLDataGridView.CreateColumn
```csharp
public GLDataGridViewColumn();
```
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_SortCompare'></a>
***
### GLDataGridViewColumn.SortCompare Field
Call back to custom sort this column.   
           Get the two cells and custom compare, return -1 first less than second, 0 equal, 1 first is greater than second 
```csharp
public Func<GLDataGridViewCell,GLDataGridViewCell,int> SortCompare;
```
##### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_FillWidth'></a>
***
### GLDataGridViewColumn.FillWidth Property
Column fill weight, for column fill FillWidth mode
```csharp
public float FillWidth { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_HeaderStyle'></a>
***
### GLDataGridViewColumn.HeaderStyle Property
Header style. If not set, uses GLDataGridView.DefaultColumnHeaderStyle
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle HeaderStyle { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_Index'></a>
***
### GLDataGridViewColumn.Index Property
Column Index 
```csharp
public int Index { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_MinimumWidth'></a>
***
### GLDataGridViewColumn.MinimumWidth Property
Minimum width in pixels 
```csharp
public int MinimumWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_Parent'></a>
***
### GLDataGridViewColumn.Parent Property
Parent data grid view 
```csharp
public GLOFC.GL4.Controls.GLDataGridView Parent { get; set; }
```
##### Property Value
[GLDataGridView](GL4.Controls.GLDataGridView 'GLOFC.GL4.Controls.GLDataGridView')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_ShowGlyph'></a>
***
### GLDataGridViewColumn.ShowGlyph Property
Show Glyph 
```csharp
public bool ShowGlyph { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_ShowHeaderText'></a>
***
### GLDataGridViewColumn.ShowHeaderText Property
Show Header text enable
```csharp
public bool ShowHeaderText { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_SortGlyphAscending'></a>
***
### GLDataGridViewColumn.SortGlyphAscending Property
Sort Glyph mode, Ascending (true) or Decending (false)
```csharp
public System.Nullable<bool> SortGlyphAscending { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_Text'></a>
***
### GLDataGridViewColumn.Text Property
Header Text 
```csharp
public string Text { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewColumn_Width'></a>
***
### GLDataGridViewColumn.Width Property
Column width in pixels
```csharp
public int Width { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
