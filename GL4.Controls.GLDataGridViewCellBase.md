##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLDataGridViewCellBase Class
Base class for various cell types  
```csharp
public abstract class GLDataGridViewCellBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLDataGridViewCellBase  

Derived  
&#8627; [GLDataGridViewCellImage](GL4.Controls.GLDataGridViewCellImage 'GLOFC.GL4.Controls.GLDataGridViewCellImage')  
&#8627; [GLDataGridViewCellText](GL4.Controls.GLDataGridViewCellText 'GLOFC.GL4.Controls.GLDataGridViewCellText')  
***
# Properties
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_Changed'></a>
***
### GLDataGridViewCellBase.Changed Property
Callback to indicate to owner cell has changed. Used internally. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewCell,bool> Changed { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_Index'></a>
***
### GLDataGridViewCellBase.Index Property
Index of cell in row 
```csharp
public int Index { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_RowParent'></a>
***
### GLDataGridViewCellBase.RowParent Property
Row Parent of cell 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewRow RowParent { get; set; }
```
##### Property Value
[GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_Selectable'></a>
***
### GLDataGridViewCellBase.Selectable Property
Is Selecable
```csharp
public bool Selectable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_SelectedNI'></a>
***
### GLDataGridViewCellBase.SelectedNI Property
Is Selected (special interface for internal use)
```csharp
public bool SelectedNI { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_SelectionChanged'></a>
***
### GLDataGridViewCellBase.SelectionChanged Property
Callback to indicate to owner that selection has changed. Used internally. 
```csharp
public System.Action<GLOFC.GL4.Controls.GLDataGridViewCell> SelectionChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_Style'></a>
***
### GLDataGridViewCellBase.Style Property
Style of cell. Override to set individual style properties, else style comes from row's DefaultCellStyle or data grid view DefaultCellStyle 
```csharp
public GLOFC.GL4.Controls.GLDataGridViewCellStyle Style { get; }
```
##### Property Value
[GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle')
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_Tag'></a>
***
### GLDataGridViewCellBase.Tag Property
User tag
```csharp
public object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellClick(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellClick(GLMouseEventArgs) Method
Click on cell
```csharp
public virtual void OnMouseCellClick(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellClick(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellDown(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellDown(GLMouseEventArgs) Method
Cell mouse down. 
```csharp
public virtual void OnMouseCellDown(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellDown(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellEnter(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellEnter(GLMouseEventArgs) Method
Cell Enter
```csharp
public virtual void OnMouseCellEnter(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellEnter(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellLeave(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellLeave(GLMouseEventArgs) Method
Cell Leave 
```csharp
public virtual void OnMouseCellLeave(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellLeave(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellMove(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellMove(GLMouseEventArgs) Method
Move in cell  
           GLMouseEventArgs will have Bounds set to cell bounds, BoundsLocation set to the top left of the cell, and Location set to the point within the cell.  
           
```csharp
public virtual void OnMouseCellMove(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellMove(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellUp(GLOFC_GLMouseEventArgs)'></a>
***
### GLDataGridViewCellBase.OnMouseCellUp(GLMouseEventArgs) Method
Cell mouse up 
```csharp
public virtual void OnMouseCellUp(GLOFC.GLMouseEventArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLDataGridViewCellBase_OnMouseCellUp(GLOFC_GLMouseEventArgs)_e'></a>
`e` [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs')  
  
  
