##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLMenuStrip Class
A Horizonal or vertical menu strip  
```csharp
public class GLMenuStrip : GLOFC.GL4.Controls.GLFlowLayoutPanel
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLPanel](GLOFC_GL4_Controls_GLPanel 'GLOFC.GL4.Controls.GLPanel') &#129106; [GLFlowLayoutPanel](GLOFC_GL4_Controls_GLFlowLayoutPanel 'GLOFC.GL4.Controls.GLFlowLayoutPanel') &#129106; GLMenuStrip  

Derived  
&#8627; [GLContextMenu](GL4.Controls.GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip()'></a>
***
### GLMenuStrip.GLMenuStrip() Constructor
Default constructor 
```csharp
public GLMenuStrip();
```
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)'></a>
***
### GLMenuStrip.GLMenuStrip(string, DockingType, float, ControlFlowDirection, GLMenuItem[]) Constructor
Construct a docking menu strip  
```csharp
public GLMenuStrip(string name, GLOFC.GL4.Controls.GLBaseControl.DockingType dock, float dockpercent, GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection direction=GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection.Right, params GLOFC.GL4.Controls.GLMenuItem[] items);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
name
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_dock'></a>
`dock` [DockingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')  
Docking mode
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_dockpercent'></a>
`dockpercent` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Docking percent
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_direction'></a>
`direction` [ControlFlowDirection](GL4.Controls.GLFlowLayoutPanel#GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection 'GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection')  
Direction (Right or Down) 
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_items'></a>
`items` [GLMenuItem](GL4.Controls.GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of menu items
  
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_System_Drawing_Rectangle_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)'></a>
***
### GLMenuStrip.GLMenuStrip(string, Rectangle, ControlFlowDirection, GLMenuItem[]) Constructor
Construct a menu strip  
```csharp
public GLMenuStrip(string name, System.Drawing.Rectangle location, GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection direction=GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection.Right, params GLOFC.GL4.Controls.GLMenuItem[] items);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_System_Drawing_Rectangle_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of strip
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_System_Drawing_Rectangle_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
location of strip
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_System_Drawing_Rectangle_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_direction'></a>
`direction` [ControlFlowDirection](GL4.Controls.GLFlowLayoutPanel#GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection 'GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection')  
Direction (Right or Down) 
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GLMenuStrip(string_System_Drawing_Rectangle_GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_GLOFC_GL4_Controls_GLMenuItem__)_items'></a>
`items` [GLMenuItem](GL4.Controls.GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of menu items
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLMenuStrip_Closing'></a>
***
### GLMenuStrip.Closing Field
Callback, all submenus are requesting to close.  Called on top level menu only. Return true to allow the close to happen. 
```csharp
public Func<GLMenuStrip,bool> Closing;
```
##### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[GLMenuStrip](GLOFC_GL4_Controls_GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Opening'></a>
***
### GLMenuStrip.Opening Field
Callback when a top level menu is opening. Passes this and the caller opentag given in the Show function  
           You can set menu items visibility and enable state in the callback.  
           
```csharp
public Action<GLMenuStrip,object> Opening;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMenuStrip](GLOFC_GL4_Controls_GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_SubmenuClosing'></a>
***
### GLMenuStrip.SubmenuClosing Field
Callback, called per submenu when it closes
```csharp
public Action<GLMenuItem,GLMenuStrip> SubmenuClosing;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMenuItem](GLOFC_GL4_Controls_GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMenuStrip](GLOFC_GL4_Controls_GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_SubmenuOpened'></a>
***
### GLMenuStrip.SubmenuOpened Field
Callback, called when a submenu is opening 
```csharp
public Action<GLMenuItem,GLMenuStrip> SubmenuOpened;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMenuItem](GLOFC_GL4_Controls_GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMenuStrip](GLOFC_GL4_Controls_GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLMenuStrip_AutoOpenDelay'></a>
***
### GLMenuStrip.AutoOpenDelay Property
Auto open delay in ms on hover over a submenu. 0 for off 
```csharp
public int AutoOpenDelay { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_IconAreaWidth'></a>
***
### GLMenuStrip.IconAreaWidth Property
Icon strip width 
```csharp
public int IconAreaWidth { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_IconStripBackColor'></a>
***
### GLMenuStrip.IconStripBackColor Property
Icon strip back color 
```csharp
public System.Drawing.Color IconStripBackColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_SubMenuBorderWidth'></a>
***
### GLMenuStrip.SubMenuBorderWidth Property
Sub menu border width
```csharp
public int SubMenuBorderWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLMenuStrip_ActivateSelected()'></a>
***
### GLMenuStrip.ActivateSelected() Method
Activate the selected item. Opens a submenu, or clicks on a normal item
```csharp
public void ActivateSelected();
```
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_CloseMenus()'></a>
***
### GLMenuStrip.CloseMenus() Method
Close all menus, checking on Closing callback for permission  
           If its a context menu, the menu will be detached from the parent 
```csharp
public void CloseMenus();
```
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_CloseSubMenus()'></a>
***
### GLMenuStrip.CloseSubMenus() Method
Close submenus of this menu 
```csharp
public void CloseSubMenus();
```
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_GetTopLevelMenu()'></a>
***
### GLMenuStrip.GetTopLevelMenu() Method
Find top level menu of this tree 
```csharp
public GLOFC.GL4.Controls.GLMenuStrip GetTopLevelMenu();
```
##### Returns
[GLMenuStrip](GL4.Controls.GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')  
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLMenuStrip.IsThisOrChildOf(GLBaseControl) Method
Return if this control is us or a child of us.
```csharp
public override bool IsThisOrChildOf(GLOFC.GL4.Controls.GLBaseControl ctrl);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_IsThisOrChildOf(GLOFC_GL4_Controls_GLBaseControl)_ctrl'></a>
`ctrl` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Move(int)'></a>
***
### GLMenuStrip.Move(int) Method
Move selected item up/left (negative count) or right/down (positive count) 
```csharp
public bool Move(int count);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_Move(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Select(int_bool)'></a>
***
### GLMenuStrip.Select(int, bool) Method
Select an item at index  
```csharp
public bool Select(int index, bool focusto);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_Select(int_bool)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of item
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Select(int_bool)_focusto'></a>
`focusto` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, change focus to item
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if changed to item
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Show(GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_bool_object)'></a>
***
### GLMenuStrip.Show(GLBaseControl, Point, bool, object) Method
Show to pop up a new context menu. Parent is normally displaycontrol.  
You can double call and the previous one is closed.  
It always makes sure right/bottom is within parent.  
```csharp
public void Show(GLOFC.GL4.Controls.GLBaseControl parent, System.Drawing.Point location, bool changewidthifrequired=false, object opentag=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuStrip_Show(GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_bool_object)_parent'></a>
`parent` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Parent of menu to attach to. Normally its the control display top level control
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Show(GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_bool_object)_location'></a>
`location` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Location to place the menu at
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Show(GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_bool_object)_changewidthifrequired'></a>
`changewidthifrequired` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If set, it will reflow the menu to not exceed parent, making the window wider if required, 
  
<a name='GLOFC_GL4_Controls_GLMenuStrip_Show(GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_bool_object)_opentag'></a>
`opentag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
Tag to pass to Opening callback
  
  
