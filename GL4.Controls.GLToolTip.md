##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLToolTip Class
Tool tip class.  
If added to GLControlDisplay, and AutomaticDelay>0 it acts as a global tooltip and displays the tooltip of the current mouseover control  
If added to another form or AutomaticDelay = 0, its manual and you need to call Show() to display it and Hide() to remove it.  
```csharp
public class GLToolTip : GLOFC.GL4.Controls.GLForeDisplayBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; GLToolTip  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLToolTip_GLToolTip()'></a>
***
### GLToolTip.GLToolTip() Constructor
Default Constructor 
```csharp
public GLToolTip();
```
  
<a name='GLOFC_GL4_Controls_GLToolTip_GLToolTip(string_System_Nullable_System_Drawing_Color_)'></a>
***
### GLToolTip.GLToolTip(string, Nullable&lt;Color&gt;) Constructor
Constructor for name and optional backcolor 
```csharp
public GLToolTip(string name, System.Nullable<System.Drawing.Color> backcolour=null);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLToolTip_GLToolTip(string_System_Nullable_System_Drawing_Color_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLToolTip_GLToolTip(string_System_Nullable_System_Drawing_Color_)_backcolour'></a>
`backcolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLToolTip_AutomaticDelay'></a>
***
### GLToolTip.AutomaticDelay Property
When placed on control display, how long in hover before opening
```csharp
public int AutomaticDelay { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLToolTip_AutoPlacementOffset'></a>
***
### GLToolTip.AutoPlacementOffset Property
How much offset to add to position when showing 
```csharp
public System.Drawing.Point AutoPlacementOffset { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GL4_Controls_GLToolTip_AutoSize'></a>
***
### GLToolTip.AutoSize Property
Autosize is disabled. Tooltips are always autosized
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLToolTip_FadeInTime'></a>
***
### GLToolTip.FadeInTime Property
Fade in time when showing. Only for global tooltips 
```csharp
public ulong FadeInTime { get; set; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
<a name='GLOFC_GL4_Controls_GLToolTip_FadeOutTime'></a>
***
### GLToolTip.FadeOutTime Property
Fade out time when hiding.  Only for global tooltips 
```csharp
public ulong FadeOutTime { get; set; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
<a name='GLOFC_GL4_Controls_GLToolTip_ShownOpacity'></a>
***
### GLToolTip.ShownOpacity Property
For global tooltip, how opaque to show the tooltip. 0-1 
```csharp
public float ShownOpacity { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Controls_GLToolTip_StringFormat'></a>
***
### GLToolTip.StringFormat Property
String format for text 
```csharp
public System.Drawing.StringFormat StringFormat { get; set; }
```
##### Property Value
[System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLToolTip_Hide()'></a>
***
### GLToolTip.Hide() Method
Hide tooltip. Can be reshown.
```csharp
public void Hide();
```
  
<a name='GLOFC_GL4_Controls_GLToolTip_Show(System_Drawing_Point_string)'></a>
***
### GLToolTip.Show(Point, string) Method
Show tooltip at position with text 
```csharp
public void Show(System.Drawing.Point pos, string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLToolTip_Show(System_Drawing_Point_string)_pos'></a>
`pos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GL4_Controls_GLToolTip_Show(System_Drawing_Point_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
