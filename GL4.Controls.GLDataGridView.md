##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridView Class
Data Grid View control  
Control does not support editing - viewing only.  
```csharp
public class GLDataGridView : GLOFC.GL4.Controls.GLBaseControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLDataGridView  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridView_GLDataGridView()'></a>
***
### GLDataGridView.GLDataGridView() Constructor
Default constructor 
```csharp
public GLDataGridView();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridView_GLDataGridView(string_System_Drawing_Rectangle)'></a>
***
### GLDataGridView.GLDataGridView(string, Rectangle) Constructor
Construct with name and bounds
```csharp
public GLDataGridView(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_GLDataGridView(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_GLDataGridView(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLDataGridView_ContextMenuColumnHeaders'></a>
***
### GLDataGridView.ContextMenuColumnHeaders Field
Context menu for column headers  
           The context menu Opening callback is fed with a tag with the class RowColPos so it knows what column and location has been clicked on. (col=-1 for top left)
```csharp
public GLContextMenu ContextMenuColumnHeaders;
```
##### Field Value
[GLContextMenu](GL4.Controls.GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ContextMenuGrid'></a>
***
### GLDataGridView.ContextMenuGrid Field
Context menu for the grid  
           The context menu Opening callback is fed with a tag with the class RowColPos so it knows what cell and location has been clicked on (row=col=-1 if none)
```csharp
public GLContextMenu ContextMenuGrid;
```
##### Field Value
[GLContextMenu](GL4.Controls.GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ContextMenuRowHeaders'></a>
***
### GLDataGridView.ContextMenuRowHeaders Field
Context menu for row headers.  
           The context menu Opening callback is fed with a tag with the class RowColPos so it knows what row and location has been clicked on. 
```csharp
public GLContextMenu ContextMenuRowHeaders;
```
##### Field Value
[GLContextMenu](GL4.Controls.GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_MouseClickOnGrid'></a>
***
### GLDataGridView.MouseClickOnGrid Field
Callback, user clicked on grid  
           * row = -1 for column headers.   
           * col = -1 for row headers.   
           * -1,-1 for invalid area in content area,   
           * -2 -2 for top left    
           
```csharp
public Action<int,int,GLMouseEventArgs> MouseClickOnGrid;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToDragSelectCells'></a>
***
### GLDataGridView.AllowUserToDragSelectCells Property
Allow user to drag cell selection to create a selection area
```csharp
public bool AllowUserToDragSelectCells { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToResizeColumnHeight'></a>
***
### GLDataGridView.AllowUserToResizeColumnHeight Property
Allow user to resize column height
```csharp
public bool AllowUserToResizeColumnHeight { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToResizeColumns'></a>
***
### GLDataGridView.AllowUserToResizeColumns Property
Allow users to resize columns
```csharp
public bool AllowUserToResizeColumns { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToResizeRows'></a>
***
### GLDataGridView.AllowUserToResizeRows Property
Allow user to resize rows (if row is not autosized) 
```csharp
public bool AllowUserToResizeRows { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToSelectCells'></a>
***
### GLDataGridView.AllowUserToSelectCells Property
Allow user to select cells individually 
```csharp
public bool AllowUserToSelectCells { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToSelectMultipleRows'></a>
***
### GLDataGridView.AllowUserToSelectMultipleRows Property
Allow user to select multiple rows
```csharp
public bool AllowUserToSelectMultipleRows { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToSelectRows'></a>
***
### GLDataGridView.AllowUserToSelectRows Property
Allow user to select rows by clicking on header
```csharp
public bool AllowUserToSelectRows { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AllowUserToSortColumns'></a>
***
### GLDataGridView.AllowUserToSortColumns Property
Allow user to click on column to sort 
```csharp
public bool AllowUserToSortColumns { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CellBorderColor'></a>
***
### GLDataGridView.CellBorderColor Property
Set cell border color 
```csharp
public System.Drawing.Color CellBorderColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CellBorderWidth'></a>
***
### GLDataGridView.CellBorderWidth Property
Set cell border width
```csharp
public int CellBorderWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnFillMode'></a>
***
### GLDataGridView.ColumnFillMode Property
Column Fill Mode 
```csharp
public GLOFC.GL4.Controls.GLDataGridView.ColFillMode ColumnFillMode { get; set; }
```
##### Property Value
[ColFillMode](GL4.Controls.GLDataGridView#GLOFC.GL4.Controls.GLDataGridView.ColFillMode 'GLOFC.GL4.Controls.GLDataGridView.ColFillMode')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnHeaderEnable'></a>
***
### GLDataGridView.ColumnHeaderEnable Property
Column Header show/no show
```csharp
public bool ColumnHeaderEnable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnHeaderHeight'></a>
***
### GLDataGridView.ColumnHeaderHeight Property
Column Header height
```csharp
public int ColumnHeaderHeight { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnPixelWidth'></a>
***
### GLDataGridView.ColumnPixelWidth Property
Find pixel width of all columns, plus borders. Does not include row area. 
```csharp
public int ColumnPixelWidth { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Columns'></a>
***
### GLDataGridView.Columns Property
List of columns.
```csharp
public System.Collections.Generic.IList<GLOFC.GL4.Controls.GLDataGridViewColumn> Columns { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLDataGridViewColumn](GLOFC_GL4_Controls_GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_DefaultAltRowCellStyle'></a>
***
### GLDataGridView.DefaultAltRowCellStyle Property
Default alternate row cell style. The DefaultCellStyle will be applied if this is not changed.  
           Applied unless overridden by an individual row DefaultCellStyle or by a cell's cell style. 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle DefaultAltRowCellStyle { get; set; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_DefaultCellStyle'></a>
***
### GLDataGridView.DefaultCellStyle Property
Default cell style. Applied unless overridden by an individual row DefaultCellStyle or by a cell's cell style. 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle DefaultCellStyle { get; set; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_DefaultColumnHeaderStyle'></a>
***
### GLDataGridView.DefaultColumnHeaderStyle Property
Default style for column headers 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle DefaultColumnHeaderStyle { get; set; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_DefaultRowHeaderStyle'></a>
***
### GLDataGridView.DefaultRowHeaderStyle Property
Default style for row headers. A Row header can override this with its own HeaderStyle 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle DefaultRowHeaderStyle { get; set; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_FirstDisplayIndex'></a>
***
### GLDataGridView.FirstDisplayIndex Property
First row on screen
```csharp
public int FirstDisplayIndex { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_HorizontalScrollVisible'></a>
***
### GLDataGridView.HorizontalScrollVisible Property
Enable Horizontal scroll bar visibility 
```csharp
public bool HorizontalScrollVisible { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_RowCountOffset'></a>
***
### GLDataGridView.RowCountOffset Property
Row count offset to add to RowIndex when showing row count 
```csharp
public int RowCountOffset { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_RowHeaderEnable'></a>
***
### GLDataGridView.RowHeaderEnable Property
Row header show/no show
```csharp
public bool RowHeaderEnable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_RowHeaderWidth'></a>
***
### GLDataGridView.RowHeaderWidth Property
Row header width 
```csharp
public int RowHeaderWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Rows'></a>
***
### GLDataGridView.Rows Property
List of rows 
```csharp
public System.Collections.Generic.IList<GLOFC.GL4.Controls.GLDataGridViewRow> Rows { get; }
```
##### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[GLDataGridViewRow](GLOFC_GL4_Controls_GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ScrollBarTheme'></a>
***
### GLDataGridView.ScrollBarTheme Property
Scroll bar theme
```csharp
public GLOFC.GL4.Controls.GLScrollBarTheme ScrollBarTheme { get; }
```
##### Property Value
[GLScrollBarTheme](GL4.Controls.GLScrollBarTheme 'GLOFC.GL4.Controls.GLScrollBarTheme')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ScrollBarWidth'></a>
***
### GLDataGridView.ScrollBarWidth Property
Scroll bar width 
```csharp
public int ScrollBarWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SelectCellSelectsRow'></a>
***
### GLDataGridView.SelectCellSelectsRow Property
Left clicking on a cell in a row selects the whole row 
```csharp
public bool SelectCellSelectsRow { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SelectedCell'></a>
***
### GLDataGridView.SelectedCell Property
Callback when a cell is selected or unselected (bool indicates)
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewCell,bool> SelectedCell { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SelectedRow'></a>
***
### GLDataGridView.SelectedRow Property
Callback when a row is selected or unselected (bool indicates)
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewRow,bool> SelectedRow { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLDataGridViewRow](GLOFC_GL4_Controls_GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SelectionCleared'></a>
***
### GLDataGridView.SelectionCleared Property
Callback when selection is cleared
```csharp
public System.Action SelectionCleared { get; set; }
```
##### Property Value
[System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SelectRowOnRightClick'></a>
***
### GLDataGridView.SelectRowOnRightClick Property
Right clicking on a cell in a row selects the whole row 
```csharp
public bool SelectRowOnRightClick { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SortAscending'></a>
***
### GLDataGridView.SortAscending Property
Sort ascending (true) or decending (false)
```csharp
public bool SortAscending { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SortColumn'></a>
***
### GLDataGridView.SortColumn Property
Sort column, -1 means not sorted. Note adding new rows causes the sort to be incorrect, but this value will maintain its value 
```csharp
public int SortColumn { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_UpperLeftBackColor'></a>
***
### GLDataGridView.UpperLeftBackColor Property
Set upper left cell back color
```csharp
public System.Drawing.Color UpperLeftBackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_UserPaintColumnHeaders'></a>
***
### GLDataGridView.UserPaintColumnHeaders Property
Callback, set to user paint column headers. Passed column, graphics and rectangle to draw in
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewColumn,System.Drawing.Graphics,System.Drawing.Rectangle> UserPaintColumnHeaders { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLDataGridViewColumn](GLOFC_GL4_Controls_GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_UserPaintRowHeaders'></a>
***
### GLDataGridView.UserPaintRowHeaders Property
Callback, set to user paint row headers. Passed row, graphics and rectangle to draw in
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewRow,System.Drawing.Graphics,System.Drawing.Rectangle> UserPaintRowHeaders { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLDataGridViewRow](GLOFC_GL4_Controls_GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_UserPaintTopLeftHeader'></a>
***
### GLDataGridView.UserPaintTopLeftHeader Property
Callback, set to user paint top left header. Passed graphics and rectangle to draw in
```csharp
public System.Action<System.Drawing.Graphics,System.Drawing.Rectangle> UserPaintTopLeftHeader { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDataGridView_VerticalScrollVisible'></a>
***
### GLDataGridView.VerticalScrollVisible Property
Enable Vertical scroll bar visibility 
```csharp
public bool VerticalScrollVisible { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridView_AddColumn(GLOFC_GL4_Controls_GLDataGridViewColumn)'></a>
***
### GLDataGridView.AddColumn(GLDataGridViewColumn) Method
Add a Column (at the end) to the grid 
```csharp
public void AddColumn(GLOFC.GL4.Controls.GLDataGridViewColumn col);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_AddColumn(GLOFC_GL4_Controls_GLDataGridViewColumn)_col'></a>
`col` [GLDataGridViewColumn](GL4.Controls.GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AddRow(GLOFC_GL4_Controls_GLDataGridViewRow_int)'></a>
***
### GLDataGridView.AddRow(GLDataGridViewRow, int) Method
Add a row. If insertatrow=-1, add to end. Else inserted before index
```csharp
public void AddRow(GLOFC.GL4.Controls.GLDataGridViewRow row, int insertatrow=-1);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_AddRow(GLOFC_GL4_Controls_GLDataGridViewRow_int)_row'></a>
`row` [GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_AddRow(GLOFC_GL4_Controls_GLDataGridViewRow_int)_insertatrow'></a>
`insertatrow` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Clear()'></a>
***
### GLDataGridView.Clear() Method
Clear the DGV 
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ClearSelection()'></a>
***
### GLDataGridView.ClearSelection() Method
Clear all selections 
```csharp
public void ClearSelection();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnPixelLeft(int)'></a>
***
### GLDataGridView.ColumnPixelLeft(int) Method
Find pixel left position of column
```csharp
public int ColumnPixelLeft(int column);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnPixelLeft(int)_column'></a>
`column` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnPixelRight(int)'></a>
***
### GLDataGridView.ColumnPixelRight(int) Method
Find pixel right position of column
```csharp
public int ColumnPixelRight(int column);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_ColumnPixelRight(int)_column'></a>
`column` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateColumn(int_int_int_string)'></a>
***
### GLDataGridView.CreateColumn(int, int, int, string) Method
Create a column. Columns must be created via this call. 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewColumn CreateColumn(int width=50, int fillwidth=100, int minwidth=10, string title="");
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateColumn(int_int_int_string)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Column width in pixels
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateColumn(int_int_int_string)_fillwidth'></a>
`fillwidth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Column fill width
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateColumn(int_int_int_string)_minwidth'></a>
`minwidth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Column minimum width in pixels
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateColumn(int_int_int_string)_title'></a>
`title` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Column title
  
##### Returns
[GLDataGridViewColumn](GL4.Controls.GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_CreateRow()'></a>
***
### GLDataGridView.CreateRow() Method
Create a row.  Rows must be created via this call
```csharp
public GLOFC.GL4.Controls.GLDataGridViewRow CreateRow();
```
##### Returns
[GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_FindCellAt(System_Drawing_Point)'></a>
***
### GLDataGridView.FindCellAt(Point) Method
Call to find a cell at position. Returns null if no cell is present at that location
```csharp
public GLOFC.GL4.Controls.GLDataGridView.RowColPos FindCellAt(System.Drawing.Point position);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_FindCellAt(System_Drawing_Point)_position'></a>
`position` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
##### Returns
[RowColPos](GL4.Controls.GLDataGridView.RowColPos 'GLOFC.GL4.Controls.GLDataGridView.RowColPos')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_GetSelectedCells()'></a>
***
### GLDataGridView.GetSelectedCells() Method
Get list of selected cells 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLDataGridViewCell> GetSelectedCells();
```
##### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_GetSelectedRows()'></a>
***
### GLDataGridView.GetSelectedRows() Method
Get list of selected rows 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLDataGridViewRow> GetSelectedRows();
```
##### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLDataGridViewRow](GLOFC_GL4_Controls_GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_LastCompleteLine()'></a>
***
### GLDataGridView.LastCompleteLine() Method
Last complete line on screen
```csharp
public int LastCompleteLine();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_RemoveColumn(int)'></a>
***
### GLDataGridView.RemoveColumn(int) Method
Remove a column
```csharp
public void RemoveColumn(int column);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_RemoveColumn(int)_column'></a>
`column` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_RemoveRow(int)'></a>
***
### GLDataGridView.RemoveRow(int) Method
remove a row at row 
```csharp
public void RemoveRow(int row);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_RemoveRow(int)_row'></a>
`row` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Scroll(int)'></a>
***
### GLDataGridView.Scroll(int) Method
Scroll the grid up or down one line 
```csharp
public void Scroll(int delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_Scroll(int)_delta'></a>
`delta` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SetColumnWidth(int_int)'></a>
***
### GLDataGridView.SetColumnWidth(int, int) Method
Adjust the column width to newwidth (in pixels). Will update FillWidth if required. 
```csharp
public void SetColumnWidth(int column, int newwidth);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_SetColumnWidth(int_int)_column'></a>
`column` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_SetColumnWidth(int_int)_newwidth'></a>
`newwidth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Sort(int_bool)'></a>
***
### GLDataGridView.Sort(int, bool) Method
Sort on column, indicate if sort ascending (true) or decending   
           Glyph will be shown on column. SortColumn and SortAscending will be updated  
           
```csharp
public void Sort(int column, bool sortascending);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridView_Sort(int_bool)_column'></a>
`column` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridView_Sort(int_bool)_sortascending'></a>
`sortascending` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLDataGridView.RowColPos](GL4.Controls.GLDataGridView.RowColPos 'GLOFC.GL4.Controls.GLDataGridView.RowColPos') | Class to hold a row, column, location and celllocation |
***
# Enums
<a name='GLOFC_GL4_Controls_GLDataGridView_ColFillMode'></a>
***
### GLDataGridView.ColFillMode Enum
Column Fill Mode Types
```csharp
public enum GLDataGridView.ColFillMode

```
##### Fields
<a name='GLOFC_GL4_Controls_GLDataGridView_ColFillMode_FillWidth'></a>
`FillWidth` 0  
Use the FillWidth weighting value on columns to set the pixel width
  
<a name='GLOFC_GL4_Controls_GLDataGridView_ColFillMode_Width'></a>
`Width` 1  
Use the Width value on columns to set the pixel width 
  
  
