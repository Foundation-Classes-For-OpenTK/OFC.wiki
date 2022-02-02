##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLScrollPanel Class
Scroll panel control.  
Must not be a child of GLControlDisplay  
```csharp
public class GLScrollPanel : GLOFC.GL4.Controls.GLPanel
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLPanel](GLOFC_GL4_Controls_GLPanel 'GLOFC.GL4.Controls.GLPanel') &#129106; GLScrollPanel  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLScrollPanel_GLScrollPanel(string)'></a>
***
### GLScrollPanel.GLScrollPanel(string) Constructor
Default Constructor 
```csharp
public GLScrollPanel(string name="SP?");
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLScrollPanel_GLScrollPanel(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_GLScrollPanel(string_System_Drawing_Rectangle)'></a>
***
### GLScrollPanel.GLScrollPanel(string, Rectangle) Constructor
Constructor with name and bounds 
```csharp
public GLScrollPanel(string name, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLScrollPanel_GLScrollPanel(string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_GLScrollPanel(string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLScrollPanel_AutoSize'></a>
***
### GLScrollPanel.AutoSize Property
Disable autosize. Not supported 
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_HorzScrollPos'></a>
***
### GLScrollPanel.HorzScrollPos Property
Horizontal scroll position get and set 
```csharp
public int HorzScrollPos { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_HorzScrollRange'></a>
***
### GLScrollPanel.HorzScrollRange Property
Horizontal scroll range 
```csharp
public int HorzScrollRange { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_VertScrollPos'></a>
***
### GLScrollPanel.VertScrollPos Property
Vertical scroll position get and set 
```csharp
public int VertScrollPos { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLScrollPanel_VertScrollRange'></a>
***
### GLScrollPanel.VertScrollRange Property
Vertical scroll range 
```csharp
public int VertScrollRange { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
