##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCellButton Class
Data grid view cell with a button.  
Inherited from GLButton. Note most of the GLBaseControl functionality GLButton inherits is not applicable and should not be used.  
The mouse call backs are implemented (MouseClick etc)  
```csharp
public class GLDataGridViewCellButton : GLOFC.GL4.Controls.GLButton,
GLOFC.GL4.Controls.GLDataGridViewCell
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') &#129106; [GLButton](GLOFC_GL4_Controls_GLButton 'GLOFC.GL4.Controls.GLButton') &#129106; GLDataGridViewCellButton  

Implements [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_GLDataGridViewCellButton()'></a>
***
### GLDataGridViewCellButton.GLDataGridViewCellButton() Constructor
Default Constructor
```csharp
public GLDataGridViewCellButton();
```
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_GLDataGridViewCellButton(System_Drawing_Rectangle_string)'></a>
***
### GLDataGridViewCellButton.GLDataGridViewCellButton(Rectangle, string) Constructor
Constructor with location and text 
```csharp
public GLDataGridViewCellButton(System.Drawing.Rectangle location, string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_GLDataGridViewCellButton(System_Drawing_Rectangle_string)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_GLDataGridViewCellButton(System_Drawing_Rectangle_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Changed'></a>
***
### GLDataGridViewCellButton.Changed Property
Callback to indicate to owner cell has changed. Used internally. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewCell,bool> Changed { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [Changed](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Changed 'GLOFC.GL4.Controls.GLDataGridViewCell.Changed')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Index'></a>
***
### GLDataGridViewCellButton.Index Property
Index of cell in row 
```csharp
public int Index { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Index](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Index 'GLOFC.GL4.Controls.GLDataGridViewCell.Index')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Margin'></a>
***
### GLDataGridViewCellButton.Margin Property
Margin, assign to Style.Margin 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.MarginType Margin { get; set; }
```
##### Property Value
[MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Padding'></a>
***
### GLDataGridViewCellButton.Padding Property
Padding, assign to Style.Padding 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.PaddingType Padding { get; set; }
```
##### Property Value
[PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_RowParent'></a>
***
### GLDataGridViewCellButton.RowParent Property
Row Parent of cell 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewRow RowParent { get; set; }
```
##### Property Value
[GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')

Implements [RowParent](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.RowParent 'GLOFC.GL4.Controls.GLDataGridViewCell.RowParent')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Selectable'></a>
***
### GLDataGridViewCellButton.Selectable Property
Is Selecable
```csharp
public bool Selectable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Selectable](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Selectable 'GLOFC.GL4.Controls.GLDataGridViewCell.Selectable')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Selected'></a>
***
### GLDataGridViewCellButton.Selected Property
Is Selected
```csharp
public bool Selected { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Selected](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Selected 'GLOFC.GL4.Controls.GLDataGridViewCell.Selected')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_SelectedNI'></a>
***
### GLDataGridViewCellButton.SelectedNI Property
Is Selected (special interface for internal use)
```csharp
public bool SelectedNI { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [SelectedNI](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.SelectedNI 'GLOFC.GL4.Controls.GLDataGridViewCell.SelectedNI')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_SelectionChanged'></a>
***
### GLDataGridViewCellButton.SelectionChanged Property
Callback to indicate to owner that selection has changed. Used internally. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewCell> SelectionChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [SelectionChanged](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.SelectionChanged 'GLOFC.GL4.Controls.GLDataGridViewCell.SelectionChanged')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Style'></a>
***
### GLDataGridViewCellButton.Style Property
Style of cell. Override to set individual style properties, else style comes from row's DefaultCellStyle or data grid view DefaultCellStyle 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle Style { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')

Implements [Style](GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.Style 'GLOFC.GL4.Controls.GLDataGridViewCell.Style')  
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)'></a>
***
### GLDataGridViewCellButton.CompareTo(GLDataGridViewCell) Method
Compare cell with another and return -1 less than, 0 equal, +1 greater than other. Used during sort
```csharp
public int CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell other);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_CompareTo(GLOFC_GL4_Controls_GLDataGridViewCell)_other'></a>
`other` [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  

Implements [CompareTo(GLDataGridViewCell)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell) 'GLOFC.GL4.Controls.GLDataGridViewCell.CompareTo(GLOFC.GL4.Controls.GLDataGridViewCell)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellClick(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellClick(GLMouseEventArgs) Method
Click on cell
```csharp
public virtual void OnMouseCellClick(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellClick(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellClick(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellClick(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellClick(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellDown(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellDown(GLMouseEventArgs) Method
Cell mouse down. 
```csharp
public virtual void OnMouseCellDown(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellDown(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellDown(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellDown(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellDown(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellEnter(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellEnter(GLMouseEventArgs) Method
Cell Enter
```csharp
public virtual void OnMouseCellEnter(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellEnter(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellEnter(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellEnter(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellEnter(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellLeave(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellLeave(GLMouseEventArgs) Method
Cell Leave 
```csharp
public virtual void OnMouseCellLeave(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellLeave(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellLeave(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellLeave(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellLeave(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellMove(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellMove(GLMouseEventArgs) Method
Move in cell  
           GLMouseEventArgs will have Bounds set to cell bounds, BoundsLocation set to the top left of the cell, and Location set to the point within the cell.  
           
```csharp
public virtual void OnMouseCellMove(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellMove(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellMove(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellMove(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellMove(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellUp(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellButton.OnMouseCellUp(GLMouseEventArgs) Method
Cell mouse up 
```csharp
public virtual void OnMouseCellUp(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_OnMouseCellUp(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  

Implements [OnMouseCellUp(GLMouseEventArgs)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellUp(GLOFC.GLMouseEventArgs) 'GLOFC.GL4.Controls.GLDataGridViewCell.OnMouseCellUp(GLOFC.GLMouseEventArgs)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)'></a>
***
### GLDataGridViewCellButton.Paint(Graphics, Rectangle) Method
Call to Paint. Used internally. 
```csharp
public void Paint(System.Drawing.Graphics gr, System.Drawing.Rectangle area);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_gr'></a>
`gr` [System.Drawing.Graphics](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Graphics 'System.Drawing.Graphics')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_Paint(System_Drawing_Graphics_System_Drawing_Rectangle)_area'></a>
`area` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  

Implements [Paint(Graphics, Rectangle)](GLOFC_GL4_Controls_GLDataGridViewCell#GLOFC_GL4_Controls_GLDataGridViewCell_Paint(System_Drawing_Graphics_System_Drawing_Rectangle) 'GLOFC.GL4.Controls.GLDataGridViewCell.Paint(System.Drawing.Graphics, System.Drawing.Rectangle)')  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_PerformAutoSize(int)'></a>
***
### GLDataGridViewCellButton.PerformAutoSize(int) Method
Call to autosize. Used internally.
```csharp
public System.Drawing.Size PerformAutoSize(int width);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellButton_PerformAutoSize(int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  

Implements [PerformAutoSize(int)](GLOFC.GL4.Controls.GLDataGridViewCell#GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int) 'GLOFC.GL4.Controls.GLDataGridViewCell.PerformAutoSize(int)')  
  
