##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLTableLayoutPanel Class
Table layout panel, using the Row and Column properties of controls to assign them to cells  
```csharp
public class GLTableLayoutPanel : GLOFC.GL4.Controls.GLPanel
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLPanel](GLOFC_GL4_Controls_GLPanel 'GLOFC.GL4.Controls.GLPanel') &#129106; GLTableLayoutPanel  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_GLTableLayoutPanel()'></a>
***
### GLTableLayoutPanel.GLTableLayoutPanel() Constructor
Default Constructor 
```csharp
public GLTableLayoutPanel();
```
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_GLTableLayoutPanel(string_System_Drawing_Rectangle)'></a>
***
### GLTableLayoutPanel.GLTableLayoutPanel(string, Rectangle) Constructor
Constructor with name and bounds 
```csharp
public GLTableLayoutPanel(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_GLTableLayoutPanel(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_GLTableLayoutPanel(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_AutoSize'></a>
***
### GLTableLayoutPanel.AutoSize Property
Autosize is not supported 
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_CellPadding'></a>
***
### GLTableLayoutPanel.CellPadding Property
Padding around each cell 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.PaddingType CellPadding { get; set; }
```
##### Property Value
[PaddingType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.PaddingType 'GLOFC.GL4.Controls.GLBaseControl.PaddingType')
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Columns'></a>
***
### GLTableLayoutPanel.Columns Property
Styles for each column 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLTableLayoutPanel.Style> Columns { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Style](GLOFC_GL4_Controls_GLTableLayoutPanel#GLOFC_GL4_Controls_GLTableLayoutPanel_Style 'GLOFC.GL4.Controls.GLTableLayoutPanel.Style')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Rows'></a>
***
### GLTableLayoutPanel.Rows Property
Styles for each row 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLTableLayoutPanel.Style> Rows { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Style](GLOFC_GL4_Controls_GLTableLayoutPanel#GLOFC_GL4_Controls_GLTableLayoutPanel_Style 'GLOFC.GL4.Controls.GLTableLayoutPanel.Style')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
#### Structs
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style'></a>
***
### GLTableLayoutPanel.Style Struct
Row and Column style. Set up in table the Rows and Columns list with definitions on each row and column and   
how you want it to size. Size can be set absolute pixels, by weighting, or autosized to maximum item in cell  
```csharp
public struct GLTableLayoutPanel.Style
```
***
# Constructors
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_Style(GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_int)'></a>
***
### GLTableLayoutPanel.Style.Style(SizeTypeEnum, int) Constructor
Constructor 
```csharp
public Style(GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum ste, int v);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_Style(GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_int)_ste'></a>
`ste` [SizeTypeEnum](GL4.Controls.GLTableLayoutPanel#GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum 'GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum')  
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_Style(GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_int)_v'></a>
`v` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeType'></a>
***
### GLTableLayoutPanel.Style.SizeType Property
Select the column or row sizing mode, Absolute, Weight or Autosize 
```csharp
public GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum SizeType { get; set; }
```
##### Property Value
[SizeTypeEnum](GL4.Controls.GLTableLayoutPanel#GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum 'GLOFC.GL4.Controls.GLTableLayoutPanel.Style.SizeTypeEnum')
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_Value'></a>
***
### GLTableLayoutPanel.Style.Value Property
Either pixel width (Absolute mode) or Weight (Weight mode)
```csharp
public int Value { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum'></a>
***
### GLTableLayoutPanel.Style.SizeTypeEnum Enum
Size Type 
```csharp
public enum GLTableLayoutPanel.Style.SizeTypeEnum

```
##### Fields
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_Absolute'></a>
`Absolute` 0  
Size is set by Value in pixels 
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_Autosize'></a>
`Autosize` 2  
Size is autosized
  
<a name='GLOFC_GL4_Controls_GLTableLayoutPanel_Style_SizeTypeEnum_Weight'></a>
`Weight` 1  
Size is determined by weight of Value against other columns 
  
  
  
