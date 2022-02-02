##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLFlowLayoutPanel Class
Flow Layout panel  
```csharp
public class GLFlowLayoutPanel : GLOFC.GL4.Controls.GLPanel
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLPanel](GLOFC_GL4_Controls_GLPanel 'GLOFC.GL4.Controls.GLPanel') &#129106; GLFlowLayoutPanel  

Derived  
&#8627; [GLMenuStrip](GL4.Controls.GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel()'></a>
***
### GLFlowLayoutPanel.GLFlowLayoutPanel() Constructor
Default Constructor
```csharp
public GLFlowLayoutPanel();
```
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)'></a>
***
### GLFlowLayoutPanel.GLFlowLayoutPanel(string, DockingType, float) Constructor
Construct with name, docking type and docking percent 
```csharp
public GLFlowLayoutPanel(string name, GLOFC.GL4.Controls.GLBaseControl.DockingType type, float dockpercent);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_type'></a>
`type` [DockingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_dockpercent'></a>
`dockpercent` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Rectangle)'></a>
***
### GLFlowLayoutPanel.GLFlowLayoutPanel(string, Rectangle) Constructor
Construct with name and bounds 
```csharp
public GLFlowLayoutPanel(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)'></a>
***
### GLFlowLayoutPanel.GLFlowLayoutPanel(string, Size, DockingType, float) Constructor
Construct with name, size, docking type and docking percentage 
```csharp
public GLFlowLayoutPanel(string name, System.Drawing.Size sizep, GLOFC.GL4.Controls.GLBaseControl.DockingType type, float dockpercentage);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_sizep'></a>
`sizep` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_type'></a>
`type` [DockingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')  
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_GLFlowLayoutPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float)_dockpercentage'></a>
`dockpercentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_AutoSizeBoth'></a>
***
### GLFlowLayoutPanel.AutoSizeBoth Property
If set, autosizes both width and height, else just only one of its width/height dependent on flow direction. AutoSize must be set 
```csharp
public bool AutoSizeBoth { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_FlowDirection'></a>
***
### GLFlowLayoutPanel.FlowDirection Property
Flow direction of panel
```csharp
public GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection FlowDirection { get; set; }
```
##### Property Value
[ControlFlowDirection](GL4.Controls.GLFlowLayoutPanel#GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection 'GLOFC.GL4.Controls.GLFlowLayoutPanel.ControlFlowDirection')
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_FlowInZOrder'></a>
***
### GLFlowLayoutPanel.FlowInZOrder Property
Flow in Z order if true, else flow in inverse Z order 
```csharp
public bool FlowInZOrder { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_FlowPadding'></a>
***
### GLFlowLayoutPanel.FlowPadding Property
Padding around flow positions to space out the flow
```csharp
public GLOFC.GL4.Controls.GLBaseControl.PaddingType FlowPadding { get; set; }
```
##### Property Value
[PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_KeepWithinParent'></a>
***
### GLFlowLayoutPanel.KeepWithinParent Property
If set, keep flow within parent bounds, else it will flow without regard to parent bounds
```csharp
public bool KeepWithinParent { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection'></a>
***
### GLFlowLayoutPanel.ControlFlowDirection Enum
Flow direction if panel 
```csharp
public enum GLFlowLayoutPanel.ControlFlowDirection

```
##### Fields
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_Down'></a>
`Down` 1  
Flow down 
  
<a name='GLOFC_GL4_Controls_GLFlowLayoutPanel_ControlFlowDirection_Right'></a>
`Right` 0  
Flow left to right 
  
  
