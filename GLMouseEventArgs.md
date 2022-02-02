##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLMouseEventArgs Class
Mouse Event Args to program  
```csharp
public class GLMouseEventArgs
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMouseEventArgs  
***
# Constructors
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)'></a>
***
### GLMouseEventArgs.GLMouseEventArgs(MouseButtons, Point, int, bool, bool, bool) Constructor
Constructor
```csharp
public GLMouseEventArgs(GLOFC.GLMouseEventArgs.MouseButtons b, System.Drawing.Point l, int c, bool alt, bool ctrl, bool sh);
```
##### Parameters
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_b'></a>
`b` [MouseButtons](GLMouseEventArgs#GLOFC.GLMouseEventArgs.MouseButtons 'GLOFC.GLMouseEventArgs.MouseButtons')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_l'></a>
`l` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_c'></a>
`c` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_alt'></a>
`alt` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_ctrl'></a>
`ctrl` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_bool_bool_bool)_sh'></a>
`sh` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)'></a>
***
### GLMouseEventArgs.GLMouseEventArgs(MouseButtons, Point, int, int, bool, bool, bool) Constructor
Constructor
```csharp
public GLMouseEventArgs(GLOFC.GLMouseEventArgs.MouseButtons b, System.Drawing.Point l, int c, int delta, bool alt, bool ctrl, bool sh);
```
##### Parameters
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_b'></a>
`b` [MouseButtons](GLMouseEventArgs#GLOFC.GLMouseEventArgs.MouseButtons 'GLOFC.GLMouseEventArgs.MouseButtons')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_l'></a>
`l` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_c'></a>
`c` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_delta'></a>
`delta` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_alt'></a>
`alt` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_ctrl'></a>
`ctrl` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(GLOFC_GLMouseEventArgs_MouseButtons_System_Drawing_Point_int_int_bool_bool_bool)_sh'></a>
`sh` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(System_Drawing_Point)'></a>
***
### GLMouseEventArgs.GLMouseEventArgs(Point) Constructor
Constructor 
```csharp
public GLMouseEventArgs(System.Drawing.Point l);
```
##### Parameters
<a name='GLOFC_GLMouseEventArgs_GLMouseEventArgs(System_Drawing_Point)_l'></a>
`l` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
  
  
***
# Properties
<a name='GLOFC_GLMouseEventArgs_Alt'></a>
***
### GLMouseEventArgs.Alt Property
Alt on 
```csharp
public bool Alt { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMouseEventArgs_Area'></a>
***
### GLMouseEventArgs.Area Property
DisplayControl - Area of mouse 
```csharp
public GLOFC.GLMouseEventArgs.AreaType Area { get; set; }
```
##### Property Value
[AreaType](GLMouseEventArgs#GLOFC.GLMouseEventArgs.AreaType 'GLOFC.GLMouseEventArgs.AreaType')
  
<a name='GLOFC_GLMouseEventArgs_Bounds'></a>
***
### GLMouseEventArgs.Bounds Property
DisplayControl - bounds of control | DGV - Bounds of cell 
```csharp
public System.Drawing.Rectangle Bounds { get; set; }
```
##### Property Value
[System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')
  
<a name='GLOFC_GLMouseEventArgs_BoundsLocation'></a>
***
### GLMouseEventArgs.BoundsLocation Property
DisplayControl - bounds location | DGV - position in cell 
```csharp
public System.Drawing.Point BoundsLocation { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLMouseEventArgs_Button'></a>
***
### GLMouseEventArgs.Button Property
Button
```csharp
public GLOFC.GLMouseEventArgs.MouseButtons Button { get; set; }
```
##### Property Value
[MouseButtons](GLMouseEventArgs#GLOFC.GLMouseEventArgs.MouseButtons 'GLOFC.GLMouseEventArgs.MouseButtons')
  
<a name='GLOFC_GLMouseEventArgs_Clicks'></a>
***
### GLMouseEventArgs.Clicks Property
Number of clicks 
```csharp
public int Clicks { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GLMouseEventArgs_Control'></a>
***
### GLMouseEventArgs.Control Property
DisplayControl - control found 
```csharp
public object Control { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_GLMouseEventArgs_Ctrl'></a>
***
### GLMouseEventArgs.Ctrl Property
Ctrl on 
```csharp
public bool Ctrl { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMouseEventArgs_Delta'></a>
***
### GLMouseEventArgs.Delta Property
Delta (used for wheel) 
```csharp
public int Delta { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GLMouseEventArgs_Handled'></a>
***
### GLMouseEventArgs.Handled Property
Has this been handled by someone? 
```csharp
public bool Handled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMouseEventArgs_Location'></a>
***
### GLMouseEventArgs.Location Property
DisplayControl - location in client area| DGV - position in cell after padding
```csharp
public System.Drawing.Point Location { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLMouseEventArgs_ScreenCoord'></a>
***
### GLMouseEventArgs.ScreenCoord Property
Position translated from viewport to screen location. Takes into account viewport and screen coord scaling. 
```csharp
public System.Drawing.Point ScreenCoord { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLMouseEventArgs_Shift'></a>
***
### GLMouseEventArgs.Shift Property
Shift on 
```csharp
public bool Shift { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMouseEventArgs_ViewportLocation'></a>
***
### GLMouseEventArgs.ViewportLocation Property
Position translated to viewport screen location. Cursor adjusted to left/top of viewport with no scaling 
```csharp
public System.Drawing.Point ViewportLocation { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
<a name='GLOFC_GLMouseEventArgs_WasFocusedAtClick'></a>
***
### GLMouseEventArgs.WasFocusedAtClick Property
Was it focused at click. Valid for Click only 
```csharp
public bool WasFocusedAtClick { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GLMouseEventArgs_WindowLocation'></a>
***
### GLMouseEventArgs.WindowLocation Property
Window location 
```csharp
public System.Drawing.Point WindowLocation { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
***
# Enums
<a name='GLOFC_GLMouseEventArgs_AreaType'></a>
***
### GLMouseEventArgs.AreaType Enum
Area hit type 
```csharp
public enum GLMouseEventArgs.AreaType

```
##### Fields
<a name='GLOFC_GLMouseEventArgs_AreaType_Bottom'></a>
`Bottom` 4  
Bottom of client (in margin/border/padding) 
  
<a name='GLOFC_GLMouseEventArgs_AreaType_Client'></a>
`Client` 0  
Client 
  
<a name='GLOFC_GLMouseEventArgs_AreaType_Left'></a>
`Left` 1  
Left of client (in margin/border/padding) 
  
<a name='GLOFC_GLMouseEventArgs_AreaType_NWSE'></a>
`NWSE` 5  
In right bottom corner (in margin/border/padding) 
  
<a name='GLOFC_GLMouseEventArgs_AreaType_Right'></a>
`Right` 3  
Right of client (in margin/border/padding)  
  
<a name='GLOFC_GLMouseEventArgs_AreaType_Top'></a>
`Top` 2  
Top of client (in margin/border/padding) 
  
  
<a name='GLOFC_GLMouseEventArgs_MouseButtons'></a>
***
### GLMouseEventArgs.MouseButtons Enum
Button (ORed together)
```csharp
public enum GLMouseEventArgs.MouseButtons

```
##### Fields
<a name='GLOFC_GLMouseEventArgs_MouseButtons_Left'></a>
`Left` 1  
Left 
  
<a name='GLOFC_GLMouseEventArgs_MouseButtons_Middle'></a>
`Middle` 2  
Middle 
  
<a name='GLOFC_GLMouseEventArgs_MouseButtons_None'></a>
`None` 0  
None 
  
<a name='GLOFC_GLMouseEventArgs_MouseButtons_Right'></a>
`Right` 4  
right 
  
  
