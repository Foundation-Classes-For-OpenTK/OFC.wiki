##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLFrameBuffer Class
Frame Buffer object, for drawing into 
```csharp
public class GLFrameBuffer :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLFrameBuffer  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLFrameBuffer_GLFrameBuffer()'></a>
***
### GLFrameBuffer.GLFrameBuffer() Constructor
Make a new frame buffer and get ID  
```csharp
public GLFrameBuffer();
```
  
***
# Properties
<a name='GLOFC_GL4_GLFrameBuffer_ColorTarget'></a>
***
### GLFrameBuffer.ColorTarget Property
Color Target number 
```csharp
public int ColorTarget { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLFrameBuffer_Height'></a>
***
### GLFrameBuffer.Height Property
Height in pixels. Set when colour texture attaches 
```csharp
public int Height { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLFrameBuffer_Id'></a>
***
### GLFrameBuffer.Id Property
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLFrameBuffer_Width'></a>
***
### GLFrameBuffer.Width Property
Width in pixels. Set when colour texture attaches 
```csharp
public int Width { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_GLRenderBuffer_int)'></a>
***
### GLFrameBuffer.AttachColor(GLRenderBuffer, int) Method
Attach a render buffer on colourtarget 
```csharp
public void AttachColor(GLOFC.GL4.GLRenderBuffer r, int colourtarget);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_GLRenderBuffer_int)_r'></a>
`r` [GLRenderBuffer](GL4.GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_GLRenderBuffer_int)_colourtarget'></a>
`colourtarget` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2D_int_int)'></a>
***
### GLFrameBuffer.AttachColor(GLTexture2D, int, int) Method
Attach a 2D texture to frame buffer on colourtarget and mipmaplevel 
```csharp
public void AttachColor(GLOFC.GL4.Textures.GLTexture2D tex, int colourtarget=0, int mipmaplevel=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2D_int_int)_tex'></a>
`tex` [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2D_int_int)_colourtarget'></a>
`colourtarget` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2D_int_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2DArray_int_int)'></a>
***
### GLFrameBuffer.AttachColor(GLTexture2DArray, int, int) Method
Attach a 2D Array texture to frame buffer on colourtarget and mipmaplevel 
```csharp
public void AttachColor(GLOFC.GL4.Textures.GLTexture2DArray tex, int colourtarget=0, int mipmaplevel=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2DArray_int_int)_tex'></a>
`tex` [GLTexture2DArray](GL4.Textures.GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2DArray_int_int)_colourtarget'></a>
`colourtarget` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColor(GLOFC_GL4_Textures_GLTexture2DArray_int_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColorLayered(GLOFC_GL4_Textures_GLTexture2DArray_int_int_int)'></a>
***
### GLFrameBuffer.AttachColorLayered(GLTexture2DArray, int, int, int) Method
Attach a 2D texture to frame buffer on colourtarget and mipmaplevel, to a specific layer 
```csharp
public void AttachColorLayered(GLOFC.GL4.Textures.GLTexture2DArray tex, int colourtarget=0, int mipmaplevel=0, int layer=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachColorLayered(GLOFC_GL4_Textures_GLTexture2DArray_int_int_int)_tex'></a>
`tex` [GLTexture2DArray](GL4.Textures.GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColorLayered(GLOFC_GL4_Textures_GLTexture2DArray_int_int_int)_colourtarget'></a>
`colourtarget` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColorLayered(GLOFC_GL4_Textures_GLTexture2DArray_int_int_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachColorLayered(GLOFC_GL4_Textures_GLTexture2DArray_int_int_int)_layer'></a>
`layer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepth(GLOFC_GL4_GLRenderBuffer)'></a>
***
### GLFrameBuffer.AttachDepth(GLRenderBuffer) Method
Attach a render buffer for the depth buffer
```csharp
public void AttachDepth(GLOFC.GL4.GLRenderBuffer r);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepth(GLOFC_GL4_GLRenderBuffer)_r'></a>
`r` [GLRenderBuffer](GL4.GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepth(GLOFC_GL4_Textures_GLTexture2D_int)'></a>
***
### GLFrameBuffer.AttachDepth(GLTexture2D, int) Method
Attach a 2D texture for the depth buffer, on mipmaplevel 
```csharp
public void AttachDepth(GLOFC.GL4.Textures.GLTexture2D tex, int mipmaplevel=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepth(GLOFC_GL4_Textures_GLTexture2D_int)_tex'></a>
`tex` [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepth(GLOFC_GL4_Textures_GLTexture2D_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepthStensil(GLOFC_GL4_GLRenderBuffer)'></a>
***
### GLFrameBuffer.AttachDepthStensil(GLRenderBuffer) Method
Attach a render buffer for the depth and stencil buffer
```csharp
public void AttachDepthStensil(GLOFC.GL4.GLRenderBuffer r);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepthStensil(GLOFC_GL4_GLRenderBuffer)_r'></a>
`r` [GLRenderBuffer](GL4.GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepthStensil(GLOFC_GL4_Textures_GLTexture2D_int)'></a>
***
### GLFrameBuffer.AttachDepthStensil(GLTexture2D, int) Method
Attach a 2D texture for the stencil and depth buffer, on mipmaplevel 
```csharp
public void AttachDepthStensil(GLOFC.GL4.Textures.GLTexture2D tex, int mipmaplevel=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepthStensil(GLOFC_GL4_Textures_GLTexture2D_int)_tex'></a>
`tex` [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachDepthStensil(GLOFC_GL4_Textures_GLTexture2D_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachStensil(GLOFC_GL4_GLRenderBuffer)'></a>
***
### GLFrameBuffer.AttachStensil(GLRenderBuffer) Method
Attach a render buffer for the stencil buffer 
```csharp
public void AttachStensil(GLOFC.GL4.GLRenderBuffer r);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachStensil(GLOFC_GL4_GLRenderBuffer)_r'></a>
`r` [GLRenderBuffer](GL4.GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachStensil(GLOFC_GL4_Textures_GLTexture2D_int)'></a>
***
### GLFrameBuffer.AttachStensil(GLTexture2D, int) Method
Attach a 2D texture for the stencil buffer, on mipmaplevel 
```csharp
public void AttachStensil(GLOFC.GL4.Textures.GLTexture2D tex, int mipmaplevel=0);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_AttachStensil(GLOFC_GL4_Textures_GLTexture2D_int)_tex'></a>
`tex` [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLFrameBuffer_AttachStensil(GLOFC_GL4_Textures_GLTexture2D_int)_mipmaplevel'></a>
`mipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_BindColor(OpenTK_Graphics_Color4)'></a>
***
### GLFrameBuffer.BindColor(Color4) Method
Changes GL target for rendering to this frame buffer, sets viewport, clears to colourback 
```csharp
public void BindColor(OpenTK.Graphics.Color4 colourback);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_BindColor(OpenTK_Graphics_Color4)_colourback'></a>
`colourback` [OpenTK.Graphics.Color4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.Color4 'OpenTK.Graphics.Color4')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_BindRead()'></a>
***
### GLFrameBuffer.BindRead() Method
Bind a framebuffer for reading to the ReadFrameBuffer target 
```csharp
public void BindRead();
```
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)'></a>
***
### GLFrameBuffer.Blit(GLFrameBuffer, ReadBufferMode, int, int, int, int, int, int, int, int, ClearBufferMask, BlitFramebufferFilter) Method
Blit from read FB into this, x0/y0/x1/y1 are source area, dx0/dy0/dx1/dy1 are destination area.   
           Mask indicates what buffer contents are to be copied: GL_COLOR_BUFFER_BIT, GL_DEPTH_BUFFER_BIT and GL_STENCIL_BUFFER_BIT.   
           Filt is the interpolation filter, GL_NEAREST or GL_LINEAR  
           
```csharp
public void Blit(GLOFC.GL4.GLFrameBuffer read, OpenTK.Graphics.OpenGL4.ReadBufferMode src, int x0, int y0, int x1, int y1, int dx0, int dy0, int dx1, int dy1, OpenTK.Graphics.OpenGL4.ClearBufferMask mask, OpenTK.Graphics.OpenGL4.BlitFramebufferFilter filt);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_read'></a>
`read` [GLFrameBuffer](GL4.GLFrameBuffer 'GLOFC.GL4.GLFrameBuffer')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_src'></a>
`src` [OpenTK.Graphics.OpenGL4.ReadBufferMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glReadBuffer.xhtml 'OpenTK.Graphics.OpenGL4.ReadBufferMode')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_x0'></a>
`x0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_y0'></a>
`y0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_x1'></a>
`x1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_y1'></a>
`y1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_dx0'></a>
`dx0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_dy0'></a>
`dy0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_dx1'></a>
`dx1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_dy1'></a>
`dy1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_mask'></a>
`mask` [OpenTK.Graphics.OpenGL4.ClearBufferMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlitFramebuffer.xhtml 'OpenTK.Graphics.OpenGL4.ClearBufferMask')  
  
<a name='GLOFC_GL4_GLFrameBuffer_Blit(GLOFC_GL4_GLFrameBuffer_OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_ClearBufferMask_OpenTK_Graphics_OpenGL4_BlitFramebufferFilter)_filt'></a>
`filt` [OpenTK.Graphics.OpenGL4.BlitFramebufferFilter](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBlitFramebuffer.xhtml 'OpenTK.Graphics.OpenGL4.BlitFramebufferFilter')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_Dispose()'></a>
***
### GLFrameBuffer.Dispose() Method
Dispose of the frame buffer 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLFrameBuffer_GetStatus(OpenTK_Graphics_OpenGL4_FramebufferTarget)'></a>
***
### GLFrameBuffer.GetStatus(FramebufferTarget) Method
Get Framebuffer completion status 
```csharp
public OpenTK.Graphics.OpenGL4.FramebufferStatus GetStatus(OpenTK.Graphics.OpenGL4.FramebufferTarget tb=OpenTK.Graphics.OpenGL4.FramebufferTarget.DrawFramebuffer);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_GetStatus(OpenTK_Graphics_OpenGL4_FramebufferTarget)_tb'></a>
`tb` [OpenTK.Graphics.OpenGL4.FramebufferTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCheckFramebufferStatus.xhtml 'OpenTK.Graphics.OpenGL4.FramebufferTarget')  
  
##### Returns
[OpenTK.Graphics.OpenGL4.FramebufferStatus](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCheckFramebufferStatus.xhtml 'OpenTK.Graphics.OpenGL4.FramebufferStatus')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)'></a>
***
### GLFrameBuffer.ReadPixels(ReadBufferMode, int, int, int, int, PixelFormat, PixelType, int) Method
Read from bound Read Frame buffer target in this pixel format and type. Bufsize indicates amount of space needed for byte array 
```csharp
public void ReadPixels(OpenTK.Graphics.OpenGL4.ReadBufferMode src, int x0, int y0, int x1, int y1, OpenTK.Graphics.OpenGL4.PixelFormat format, OpenTK.Graphics.OpenGL4.PixelType type, int bufsize);
```
##### Parameters
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_src'></a>
`src` [OpenTK.Graphics.OpenGL4.ReadBufferMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glReadBuffer.xhtml 'OpenTK.Graphics.OpenGL4.ReadBufferMode')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_x0'></a>
`x0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_y0'></a>
`y0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_x1'></a>
`x1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_y1'></a>
`y1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_format'></a>
`format` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_type'></a>
`type` [OpenTK.Graphics.OpenGL4.PixelType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelType')  
  
<a name='GLOFC_GL4_GLFrameBuffer_ReadPixels(OpenTK_Graphics_OpenGL4_ReadBufferMode_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_int)_bufsize'></a>
`bufsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLFrameBuffer_UnBind()'></a>
***
### GLFrameBuffer.UnBind() Method
Unbind this framebuffer for rendering 
```csharp
public static void UnBind();
```
  
<a name='GLOFC_GL4_GLFrameBuffer_UnbindRead()'></a>
***
### GLFrameBuffer.UnbindRead() Method
Unbind the read frame buffer 
```csharp
public static void UnbindRead();
```
  
