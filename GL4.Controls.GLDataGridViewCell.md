##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCell Interface
Data grid view cell interface  
```csharp
public interface GLDataGridViewCell
```

Derived  
&#8627; [GLDataGridViewCellButton](GL4.Controls.GLDataGridViewCellButton 'GLOFC.GL4.Controls.GLDataGridViewCellButton')  
&#8627; [GLDataGridViewCellImage](GL4.Controls.GLDataGridViewCellImage 'GLOFC.GL4.Controls.GLDataGridViewCellImage')  
&#8627; [GLDataGridViewCellText](GL4.Controls.GLDataGridViewCellText 'GLOFC.GL4.Controls.GLDataGridViewCellText')  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Changed'></a>
***
### GLDataGridViewCell.Changed Property
Callback to indicate to owner cell has changed. Used internally. 
```csharp
System.Action<GLOFC.GL4.Controls.GLDataGridViewCell,bool> Changed { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Index'></a>
***
### GLDataGridViewCell.Index Property
Index of cell in row 
```csharp
int Index { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_RowParent'></a>
***
### GLDataGridViewCell.RowParent Property
Row Parent of cell 
```csharp
GLOFC.GL4.Controls.GLDataGridViewRow RowParent { get; set; }
```
##### Property Value
[GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Selectable'></a>
***
### GLDataGridViewCell.Selectable Property
Is Selecable
```csharp
bool Selectable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Selected'></a>
***
### GLDataGridViewCell.Selected Property
Is Selected
```csharp
bool Selected { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_SelectedNI'></a>
***
### GLDataGridViewCell.SelectedNI Property
Is Selected (special interface for internal use)
```csharp
bool SelectedNI { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_SelectionChanged'></a>
***
### GLDataGridViewCell.SelectionChanged Property
Callback to indicate to owner that selection has changed. Used internally. 
```csharp
System.Action<GLOFC.GL4.Controls.GLDataGridViewCell> SelectionChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Style'></a>
***
### GLDataGridViewCell.Style Property
Style of cell. Override to set individual style properties, else style comes from row's DefaultCellStyle or data grid view DefaultCellStyle 
```csharp
GLOFC.GL4.Controls.GLDataGridViewCellStyle Style { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Tag'></a>
***
### GLDataGridViewCell.Tag Property
User tag
```csharp
object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)'></a>
***
### GLDataGridViewCell.CompareTo(GLDataGridViewCell) Method
Compare cell with another and return -1 less than, 0 equal, +1 greater than other. Used during sort
```csharp
int CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)_other'></a>
`other` [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellClick(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellClick(GLMouseEventArgs) Method
Click on cell
```csharp
void OnMouseCellClick(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellClick(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellDown(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellDown(GLMouseEventArgs) Method
Cell mouse down. 
```csharp
void OnMouseCellDown(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellDown(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellEnter(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellEnter(GLMouseEventArgs) Method
Cell Enter
```csharp
void OnMouseCellEnter(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellEnter(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellLeave(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellLeave(GLMouseEventArgs) Method
Cell Leave 
```csharp
void OnMouseCellLeave(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellLeave(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellMove(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellMove(GLMouseEventArgs) Method
Move in cell  
           GLMouseEventArgs will have Bounds set to cell bounds, BoundsLocation set to the top left of the cell, and Location set to the point within the cell.  
           
```csharp
void OnMouseCellMove(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellMove(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellUp(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCell.OnMouseCellUp(GLMouseEventArgs) Method
Cell mouse up 
```csharp
void OnMouseCellUp(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_OnMouseCellUp(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)'></a>
***
### GLDataGridViewCell.Paint(Graphics, Rectangle) Method
Call to Paint. Used internally. 
```csharp
void Paint(System.Drawing.Graphics gr, System.Drawing.Rectangle area);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_gr'></a>
`gr` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_area'></a>
`area` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_PerformAutoSize(int)'></a>
***
### GLDataGridViewCell.PerformAutoSize(int) Method
Call to autosize. Used internally.
```csharp
System.Drawing.Size PerformAutoSize(int width);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCell_PerformAutoSize(int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
  
