##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderBuffer Class
A render buffer can be used as a target for GLFrameBuffer instead of a texture
```csharp
public class GLRenderBuffer :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderBuffer  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderBuffer_GLRenderBuffer()'></a>
***
### GLRenderBuffer.GLRenderBuffer() Constructor
Construct a buffer 
```csharp
public GLRenderBuffer();
```
  
***
# Properties
<a name='GLOFC_GL4_GLRenderBuffer_Height'></a>
***
### GLRenderBuffer.Height Property
Height of buffer in pixels 
```csharp
public int Height { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderBuffer_Id'></a>
***
### GLRenderBuffer.Id Property
GL ID
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderBuffer_Samples'></a>
***
### GLRenderBuffer.Samples Property
Sample depth for multisample buffers
```csharp
public int Samples { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderBuffer_Width'></a>
***
### GLRenderBuffer.Width Property
Width of buffer in pixels
```csharp
public int Width { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderBuffer_Allocate(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int)'></a>
***
### GLRenderBuffer.Allocate(RenderbufferStorage, int, int) Method
Allocate a non multisampled buffer of width and height, and bind to target Renderbuffer 
```csharp
public void Allocate(OpenTK.Graphics.OpenGL4.RenderbufferStorage storage, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderBuffer_Allocate(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int)_storage'></a>
`storage` [OpenTK.Graphics.OpenGL4.RenderbufferStorage](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glRenderbufferStorage.xhtml 'OpenTK.Graphics.OpenGL4.RenderbufferStorage')  
  
<a name='GLOFC_GL4_GLRenderBuffer_Allocate(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_Allocate(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderBuffer_AllocateMultisample(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int_int)'></a>
***
### GLRenderBuffer.AllocateMultisample(RenderbufferStorage, int, int, int) Method
Allocate a multisample buffer of width, height, and samples depth, and bind to target Renderbuffer 
```csharp
public void AllocateMultisample(OpenTK.Graphics.OpenGL4.RenderbufferStorage storage, int width, int height, int samples);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderBuffer_AllocateMultisample(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int_int)_storage'></a>
`storage` [OpenTK.Graphics.OpenGL4.RenderbufferStorage](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glRenderbufferStorage.xhtml 'OpenTK.Graphics.OpenGL4.RenderbufferStorage')  
  
<a name='GLOFC_GL4_GLRenderBuffer_AllocateMultisample(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_AllocateMultisample(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_AllocateMultisample(OpenTK_Graphics_OpenGL4_RenderbufferStorage_int_int_int)_samples'></a>
`samples` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)'></a>
***
### GLRenderBuffer.CopyFrom(int, ImageTarget, int, int, int, int, int, int, int, int) Method
From the any type of ImageTarget into this
```csharp
public void CopyFrom(int srcid, OpenTK.Graphics.OpenGL4.ImageTarget srctype, int srcmiplevel, int sx, int sy, int sz, int dx, int dy, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_srcid'></a>
`srcid` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_srctype'></a>
`srctype` [OpenTK.Graphics.OpenGL4.ImageTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyImageSubData.xhtml 'OpenTK.Graphics.OpenGL4.ImageTarget')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_srcmiplevel'></a>
`srcmiplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_sx'></a>
`sx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_sy'></a>
`sy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_sz'></a>
`sz` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_dx'></a>
`dx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_dy'></a>
`dy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderBuffer_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderBuffer_Dispose()'></a>
***
### GLRenderBuffer.Dispose() Method
Dispose of the buffer 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLRenderBuffer_UnBind()'></a>
***
### GLRenderBuffer.UnBind() Method
Unbind the buffer from the render buffer target 
```csharp
public static void UnBind();
```
  
