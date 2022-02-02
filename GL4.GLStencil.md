##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLStencil Class
Stencil Control functions, for use manually or via Operations  
To draw, the stuff you want to keep use SetStencil() which fills up those pixels with 1   
To mask the rest, use OnlyIfEqual(0) which will allow painting only if stencil pixels are 0 (the default)  
To only draw in the stencil area, use OnlyIfEqual(1)  
```csharp
public static class GLStencil
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLStencil  
***
# Methods
<a name='GLOFC_GL4_GLStencil_ClearStencilBuffer()'></a>
***
### GLStencil.ClearStencilBuffer() Method
Clear the stencil 
```csharp
public static void ClearStencilBuffer();
```
  
<a name='GLOFC_GL4_GLStencil_Off()'></a>
***
### GLStencil.Off() Method
Disable stencil testing 
```csharp
public static void Off();
```
  
<a name='GLOFC_GL4_GLStencil_OnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLStencil.OnlyIf(StencilFunction, int, int, StencilFace) Method
Use after drawing, to set up next draw with stencil conditions  
Set up the stencil condition  
```csharp
public static void OnlyIf(OpenTK.Graphics.OpenGL4.StencilFunction function, int refvalue=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_GLStencil_OnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_function'></a>
`function` [OpenTK.Graphics.OpenGL4.StencilFunction](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFunction')  
Stencil function
  
<a name='GLOFC_GL4_GLStencil_OnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_GLStencil_OnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_GLStencil_OnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
<a name='GLOFC_GL4_GLStencil_OnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLStencil.OnlyIfEqual(int, int, StencilFace) Method
Use after drawing, setup for equal function  
```csharp
public static void OnlyIfEqual(int refvalue=0, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_GLStencil_OnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_GLStencil_OnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_GLStencil_OnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
<a name='GLOFC_GL4_GLStencil_OnlyIfGreater(int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLStencil.OnlyIfGreater(int, int, StencilFace) Method
Use after drawing, setup for greater function  
```csharp
public static void OnlyIfGreater(int refvalue=2, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_GLStencil_OnlyIfGreater(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_GLStencil_OnlyIfGreater(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_GLStencil_OnlyIfGreater(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
<a name='GLOFC_GL4_GLStencil_OnlyIfLess(int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLStencil.OnlyIfLess(int, int, StencilFace) Method
Use after drawing, setup for less function  
```csharp
public static void OnlyIfLess(int refvalue=0, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_GLStencil_OnlyIfLess(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_GLStencil_OnlyIfLess(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_GLStencil_OnlyIfLess(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
<a name='GLOFC_GL4_GLStencil_SetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)'></a>
***
### GLStencil.SetStencil(int, int, StencilFace, int) Method
Setup and enable stencil  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilOpSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilMask.xhtml</href>
```csharp
public static void SetStencil(int refvalue=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack, int stencilactivebits=255);
```
##### Parameters
<a name='GLOFC_GL4_GLStencil_SetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_GLStencil_SetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_GLStencil_SetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
<a name='GLOFC_GL4_GLStencil_SetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_stencilactivebits'></a>
`stencilactivebits` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Which bits are allowed to change when writing V to stencil buffer
  
  
