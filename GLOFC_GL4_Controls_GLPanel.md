#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
## GLPanel Class
Panel control. Used to encapsulate other controls inside it.  
```csharp
public class GLPanel : GLOFC.GL4.Controls.GLBaseControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; GLPanel  

Derived  
&#8627; [GLFlowLayoutPanel](GLOFC_GL4_Controls_GLFlowLayoutPanel 'GLOFC.GL4.Controls.GLFlowLayoutPanel')  
&#8627; [GLScrollPanel](GLOFC_GL4_Controls_GLScrollPanel 'GLOFC.GL4.Controls.GLScrollPanel')  
&#8627; [GLTableLayoutPanel](GLOFC_GL4_Controls_GLTableLayoutPanel 'GLOFC.GL4.Controls.GLTableLayoutPanel')  
&#8627; [GLTabPage](GLOFC_GL4_Controls_GLTabPage 'GLOFC.GL4.Controls.GLTabPage')  
### Constructors
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel()'></a>
## GLPanel.GLPanel() Constructor
Default Constructor 
```csharp
public GLPanel();
```
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)'></a>
## GLPanel.GLPanel(string, DockingType, float, Nullable&lt;Color&gt;) Constructor
Constructor with name, docking type, docking percent, and optional backcolour
```csharp
public GLPanel(string name, GLOFC.GL4.Controls.GLBaseControl.DockingType type, float dockpercent, System.Nullable<System.Drawing.Color> backcolour=null);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_type'></a>
`type` [DockingType](GLOFC_GL4_Controls_GLBaseControl#GLOFC_GL4_Controls_GLBaseControl_DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_dockpercent'></a>
`dockpercent` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_backcolour'></a>
`backcolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Rectangle_System_Nullable_System_Drawing_Color_)'></a>
## GLPanel.GLPanel(string, Rectangle, Nullable&lt;Color&gt;) Constructor
Construtor with name, bounds, and optional back color
```csharp
public GLPanel(string name, System.Drawing.Rectangle location, System.Nullable<System.Drawing.Color> backcolour=null);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Rectangle_System_Nullable_System_Drawing_Color_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Rectangle_System_Nullable_System_Drawing_Color_)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Rectangle_System_Nullable_System_Drawing_Color_)_backcolour'></a>
`backcolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)'></a>
## GLPanel.GLPanel(string, Size, DockingType, float, Nullable&lt;Color&gt;) Constructor
Constructor with name, size, docking type, docking percent, and optional backcolour
```csharp
public GLPanel(string name, System.Drawing.Size sizep, GLOFC.GL4.Controls.GLBaseControl.DockingType type, float dockpercentage, System.Nullable<System.Drawing.Color> backcolour=null);
```
#### Parameters
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_sizep'></a>
`sizep` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_type'></a>
`type` [DockingType](GLOFC_GL4_Controls_GLBaseControl#GLOFC_GL4_Controls_GLBaseControl_DockingType 'GLOFC.GL4.Controls.GLBaseControl.DockingType')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_dockpercentage'></a>
`dockpercentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_Controls_GLPanel_GLPanel(string_System_Drawing_Size_GLOFC_GL4_Controls_GLBaseControl_DockingType_float_System_Nullable_System_Drawing_Color_)_backcolour'></a>
`backcolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
  
