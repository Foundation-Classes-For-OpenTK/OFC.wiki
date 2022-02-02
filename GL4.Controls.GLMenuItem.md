##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLMenuItem Class
Menu item for Menu strip control  
```csharp
public class GLMenuItem : GLOFC.GL4.Controls.GLCheckBoxBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') &#129106; [GLCheckBoxBase](GLOFC_GL4_Controls_GLCheckBoxBase 'GLOFC.GL4.Controls.GLCheckBoxBase') &#129106; GLMenuItem  

Derived  
&#8627; [GLAutoCheckBoxMenuItem](GL4.Controls.GLAutoCheckBoxMenuItem 'GLOFC.GL4.Controls.GLAutoCheckBoxMenuItem')  
&#8627; [GLSubmenuMenuItem](GL4.Controls.GLSubmenuMenuItem 'GLOFC.GL4.Controls.GLSubmenuMenuItem')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLMenuItem_GLMenuItem()'></a>
***
### GLMenuItem.GLMenuItem() Constructor
Default Constructor 
```csharp
public GLMenuItem();
```
  
<a name='GLOFC_GL4_Controls_GLMenuItem_GLMenuItem(string_string)'></a>
***
### GLMenuItem.GLMenuItem(string, string) Constructor
Constructor with name and optional text 
```csharp
public GLMenuItem(string name, string text="");
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMenuItem_GLMenuItem(string_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLMenuItem_GLMenuItem(string_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLMenuItem_DisableHoverHighlight'></a>
***
### GLMenuItem.DisableHoverHighlight Property
If to disable the hover over highlight 
```csharp
public bool DisableHoverHighlight { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMenuItem_Highlighted'></a>
***
### GLMenuItem.Highlighted Property
If the item is highlighted 
```csharp
public bool Highlighted { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMenuItem_IconAreaEnable'></a>
***
### GLMenuItem.IconAreaEnable Property
To enable the icon area on left. Used for sub menu items
```csharp
public bool IconAreaEnable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMenuItem_SubMenuItems'></a>
***
### GLMenuItem.SubMenuItems Property
List of sub menu items associated with this this item 
```csharp
public System.Collections.Generic.List<GLOFC.GL4.Controls.GLBaseControl> SubMenuItems { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Controls_GLMenuItem_TickBoxReductionRatio'></a>
***
### GLMenuItem.TickBoxReductionRatio Property
Ratio to reduce the tick relative to client area 
```csharp
public float TickBoxReductionRatio { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
