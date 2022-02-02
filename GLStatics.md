##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLStatics Class
GL Statics functions are generic to GL as a whole (not specifically for GL4).  Most of these are used by the render state so you don't have to control them manually.  
Extensions and HasExtensions is useful to know if your GL has a specific GL extension.  
Check is used to verify GL is happy and can be sprinkled around your code to make sure nothing is wrong.  
```csharp
public static class GLStatics
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLStatics  
***
# Methods
<a name='GLOFC_GLStatics_Check(string_int)'></a>
***
### GLStatics.Check(string, int) Method
Call to check that the GL system is okay. GL stores errors in GetError() and you must explicitly check.  
```csharp
public static void Check(string sourceFilePath="", int sourceLineNumber=0);
```
##### Parameters
<a name='GLOFC_GLStatics_Check(string_int)_sourceFilePath'></a>
`sourceFilePath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GLStatics_Check(string_int)_sourceLineNumber'></a>
`sourceLineNumber` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GLStatics_ClearBuffer(OpenTK_Graphics_OpenGL_ClearBufferMask)'></a>
***
### GLStatics.ClearBuffer(ClearBufferMask) Method
Clear buffer set using ClearBufferMask  
```csharp
public static void ClearBuffer(OpenTK.Graphics.OpenGL.ClearBufferMask mask);
```
##### Parameters
<a name='GLOFC_GLStatics_ClearBuffer(OpenTK_Graphics_OpenGL_ClearBufferMask)_mask'></a>
`mask` [OpenTK.Graphics.OpenGL.ClearBufferMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClear.xml 'OpenTK.Graphics.OpenGL.ClearBufferMask')  
  
  
<a name='GLOFC_GLStatics_ClearDepthBuffer()'></a>
***
### GLStatics.ClearDepthBuffer() Method
Clear depth buffer  
```csharp
public static void ClearDepthBuffer();
```
  
<a name='GLOFC_GLStatics_ClearDepthBuffer(int)'></a>
***
### GLStatics.ClearDepthBuffer(int) Method
Clear depth buffer to value  
```csharp
public static void ClearDepthBuffer(int s);
```
##### Parameters
<a name='GLOFC_GLStatics_ClearDepthBuffer(int)_s'></a>
`s` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GLStatics_ClearStencilBuffer()'></a>
***
### GLStatics.ClearStencilBuffer() Method
Clear stencil buffer  
```csharp
public static void ClearStencilBuffer();
```
  
<a name='GLOFC_GLStatics_ClearStencilBuffer(int)'></a>
***
### GLStatics.ClearStencilBuffer(int) Method
Clear depth buffer to value  
```csharp
public static void ClearStencilBuffer(int s);
```
##### Parameters
<a name='GLOFC_GLStatics_ClearStencilBuffer(int)_s'></a>
`s` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GLStatics_ColorMasks(bool_bool_bool_bool)'></a>
***
### GLStatics.ColorMasks(bool, bool, bool, bool) Method
Set colour masks in use  
```csharp
public static void ColorMasks(bool red, bool green, bool blue, bool alpha);
```
##### Parameters
<a name='GLOFC_GLStatics_ColorMasks(bool_bool_bool_bool)_red'></a>
`red` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStatics_ColorMasks(bool_bool_bool_bool)_green'></a>
`green` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStatics_ColorMasks(bool_bool_bool_bool)_blue'></a>
`blue` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStatics_ColorMasks(bool_bool_bool_bool)_alpha'></a>
`alpha` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GLStatics_EnableDebug(OpenTK_Graphics_OpenGL_DebugProc)'></a>
***
### GLStatics.EnableDebug(DebugProc) Method
Enable GL debug proc and vector to this function  
```csharp
public static bool EnableDebug(OpenTK.Graphics.OpenGL.DebugProc callback);
```
##### Parameters
<a name='GLOFC_GLStatics_EnableDebug(OpenTK_Graphics_OpenGL_DebugProc)_callback'></a>
`callback` [OpenTK.Graphics.OpenGL.DebugProc](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glDebugMessageCallback.xhtml 'OpenTK.Graphics.OpenGL.DebugProc')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStatics_Extensions()'></a>
***
### GLStatics.Extensions() Method
Return list of extensions  
```csharp
public static string[] Extensions();
```
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStatics_Finish()'></a>
***
### GLStatics.Finish() Method
Push all GL commands to pipeline  
```csharp
public static void Finish();
```
  
<a name='GLOFC_GLStatics_Flush()'></a>
***
### GLStatics.Flush() Method
Flush GL pipeline - avoid  
```csharp
public static void Flush();
```
  
<a name='GLOFC_GLStatics_GetContext()'></a>
***
### GLStatics.GetContext() Method
Get the currentopenGL rendering context handle.  
```csharp
public static System.IntPtr GetContext();
```
##### Returns
[System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')  
  
<a name='GLOFC_GLStatics_HasExtensions(string)'></a>
***
### GLStatics.HasExtensions(string) Method
Has GL got this extension?  
```csharp
public static bool HasExtensions(string s);
```
##### Parameters
<a name='GLOFC_GLStatics_HasExtensions(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStatics_RegisterAllocation(System_Type)'></a>
***
### GLStatics.RegisterAllocation(Type) Method
Register an allocation of type T  
```csharp
public static void RegisterAllocation(System.Type t);
```
##### Parameters
<a name='GLOFC_GLStatics_RegisterAllocation(System_Type)_t'></a>
`t` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
  
  
<a name='GLOFC_GLStatics_RegisterDeallocation(System_Type)'></a>
***
### GLStatics.RegisterDeallocation(Type) Method
Register an deallocation of type T  
```csharp
public static void RegisterDeallocation(System.Type t);
```
##### Parameters
<a name='GLOFC_GLStatics_RegisterDeallocation(System_Type)_t'></a>
`t` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
  
  
<a name='GLOFC_GLStatics_SetEnable(OpenTK_Graphics_OpenGL_EnableCap_bool)'></a>
***
### GLStatics.SetEnable(EnableCap, bool) Method
Set a EnableCap flag to state  
```csharp
public static void SetEnable(OpenTK.Graphics.OpenGL.EnableCap c, bool state);
```
##### Parameters
<a name='GLOFC_GLStatics_SetEnable(OpenTK_Graphics_OpenGL_EnableCap_bool)_c'></a>
`c` [OpenTK.Graphics.OpenGL.EnableCap](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glEnable.xhtml 'OpenTK.Graphics.OpenGL.EnableCap')  
  
<a name='GLOFC_GLStatics_SetEnable(OpenTK_Graphics_OpenGL_EnableCap_bool)_state'></a>
`state` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GLStatics_VerifyAllDeallocated()'></a>
***
### GLStatics.VerifyAllDeallocated() Method
Verify all deallocated - call at the end of your program after Items.Dispose()  
```csharp
public static void VerifyAllDeallocated();
```
  
