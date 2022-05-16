##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.WinForm](Class-List#GLOFC.WinForm 'GLOFC.WinForm')
***
### GLControlKeyOverride Class
GLControl specialised to override key handling  
```csharp
public class GLControlKeyOverride : OpenTK.GLControl
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.MarshalByRefObject](https://docs.microsoft.com/en-us/dotnet/api/System.MarshalByRefObject 'System.MarshalByRefObject') &#129106; [System.ComponentModel.Component](https://docs.microsoft.com/en-us/dotnet/api/System.ComponentModel.Component 'System.ComponentModel.Component') &#129106; [System.Windows.Forms.Control](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Control 'System.Windows.Forms.Control') &#129106; [System.Windows.Forms.ScrollableControl](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.ScrollableControl 'System.Windows.Forms.ScrollableControl') &#129106; [System.Windows.Forms.ContainerControl](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.ContainerControl 'System.Windows.Forms.ContainerControl') &#129106; [System.Windows.Forms.UserControl](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.UserControl 'System.Windows.Forms.UserControl') &#129106; [OpenTK.GLControl](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.GLControl 'OpenTK.GLControl') &#129106; GLControlKeyOverride  
***
# Constructors
<a name='GLOFC_WinForm_GLControlKeyOverride_GLControlKeyOverride(OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)'></a>
***
### GLControlKeyOverride.GLControlKeyOverride(GraphicsMode, int, int, GraphicsContextFlags) Constructor
Constructor 
```csharp
public GLControlKeyOverride(OpenTK.Graphics.GraphicsMode m, int major, int minor, OpenTK.Graphics.GraphicsContextFlags flags);
```
##### Parameters
<a name='GLOFC_WinForm_GLControlKeyOverride_GLControlKeyOverride(OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_m'></a>
`m` [OpenTK.Graphics.GraphicsMode](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.GraphicsMode 'OpenTK.Graphics.GraphicsMode')  
  
<a name='GLOFC_WinForm_GLControlKeyOverride_GLControlKeyOverride(OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_major'></a>
`major` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_WinForm_GLControlKeyOverride_GLControlKeyOverride(OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_minor'></a>
`minor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_WinForm_GLControlKeyOverride_GLControlKeyOverride(OpenTK_Graphics_GraphicsMode_int_int_OpenTK_Graphics_GraphicsContextFlags)_flags'></a>
`flags` [OpenTK.Graphics.GraphicsContextFlags](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.GraphicsContextFlags 'OpenTK.Graphics.GraphicsContextFlags')  
  
  
***
# Properties
<a name='GLOFC_WinForm_GLControlKeyOverride_Profile'></a>
***
### GLControlKeyOverride.Profile Property
GL profile 
```csharp
public GLOFC.GLWindowControl.GLProfile Profile { get; set; }
```
##### Property Value
[GLProfile](GLWindowControl#GLOFC.GLWindowControl.GLProfile 'GLOFC.GLWindowControl.GLProfile')
  
***
# Methods
<a name='GLOFC_WinForm_GLControlKeyOverride_IsInputKey(System_Windows_Forms_Keys)'></a>
***
### GLControlKeyOverride.IsInputKey(Keys) Method
Override key handling 
```csharp
protected override bool IsInputKey(System.Windows.Forms.Keys keyData);
```
##### Parameters
<a name='GLOFC_WinForm_GLControlKeyOverride_IsInputKey(System_Windows_Forms_Keys)_keyData'></a>
`keyData` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
