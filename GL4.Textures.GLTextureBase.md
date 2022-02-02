##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLTextureBase Class
Base class for all texture types. Abstract class so cannot be instanced itself.  
```csharp
public abstract class GLTextureBase :
GLOFC.GL4.IGLTexture,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLTextureBase  

Derived  
&#8627; [GLTexture1D](GL4.Textures.GLTexture1D 'GLOFC.GL4.Textures.GLTexture1D')  
&#8627; [GLTexture1DArray](GL4.Textures.GLTexture1DArray 'GLOFC.GL4.Textures.GLTexture1DArray')  
&#8627; [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
&#8627; [GLTexture2DArray](GL4.Textures.GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray')  
&#8627; [GLTexture3D](GL4.Textures.GLTexture3D 'GLOFC.GL4.Textures.GLTexture3D')  

Implements [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLTextureBase_GLTextureBase()'></a>
***
### GLTextureBase.GLTextureBase() Constructor
Constructor 
```csharp
protected GLTextureBase();
```
  
***
# Properties
<a name='GLOFC_GL4_Textures_GLTextureBase_ArbNumber'></a>
***
### GLTextureBase.ArbNumber Property
ARB is only acquired after getting it the first time. Use AquireARB. -1 if not acquired 
```csharp
public long ArbNumber { get; }
```
##### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')

Implements [ArbNumber](GL4.IGLTexture#GLOFC.GL4.IGLTexture.ArbNumber 'GLOFC.GL4.IGLTexture.ArbNumber')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BitMaps'></a>
***
### GLTextureBase.BitMaps Property
If keeping a list, bitmap, even if not owned
```csharp
public System.Drawing.Bitmap[] BitMaps { get; set; }
```
##### Property Value
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Depth'></a>
***
### GLTextureBase.Depth Property
Depth of texture. Depth is no of bitmaps down for 2darray/3d. 
```csharp
public int Depth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DepthIndex'></a>
***
### GLTextureBase.DepthIndex Property
Can be used to record what z depth we have got to on bitmap filling 
```csharp
public int DepthIndex { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DepthLeftIndex'></a>
***
### GLTextureBase.DepthLeftIndex Property
How many are left from DepthIndex onwards
```csharp
public int DepthLeftIndex { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Height'></a>
***
### GLTextureBase.Height Property
Height of texture 
```csharp
public int Height { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Height](GL4.IGLTexture#GLOFC.GL4.IGLTexture.Height 'GLOFC.GL4.IGLTexture.Height')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Id'></a>
***
### GLTextureBase.Id Property
GL ID 
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLTexture#GLOFC.GL4.IGLTexture.Id 'GLOFC.GL4.IGLTexture.Id')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_InternalFormat'></a>
***
### GLTextureBase.InternalFormat Property
Internal format of texture  
           See <href> https://www.khronos.org/opengl/wiki/Image_Format</href> and the table in <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml</href>
```csharp
public OpenTK.Graphics.OpenGL4.SizedInternalFormat InternalFormat { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_KeepBitmapList'></a>
***
### GLTextureBase.KeepBitmapList Property
We keep bitmap records if any are owned, or this is set
```csharp
public bool KeepBitmapList { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapAutoGenNeeded'></a>
***
### GLTextureBase.MipMapAutoGenNeeded Property
Requires autogen of mip map.  Set if you load a bitmap with mipmaps less than MipMapLevels, you manually clear
```csharp
public bool MipMapAutoGenNeeded { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapLevels'></a>
***
### GLTextureBase.MipMapLevels Property
Number of mip map levels in texture 
```csharp
public int MipMapLevels { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MultiSample'></a>
***
### GLTextureBase.MultiSample Property
Multisample count.  If non zero, multisample texture
```csharp
public int MultiSample { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_OwnBitMaps'></a>
***
### GLTextureBase.OwnBitMaps Property
If bitmap is owned
```csharp
public bool[] OwnBitMaps { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Size'></a>
***
### GLTextureBase.Size Property
Size 
```csharp
public System.Drawing.Size Size { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Width'></a>
***
### GLTextureBase.Width Property
Width of texture. Width and Height is always the width/height of the first bitmap in z=0. 
```csharp
public int Width { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Width](GL4.IGLTexture#GLOFC.GL4.IGLTexture.Width 'GLOFC.GL4.IGLTexture.Width')  
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLTextureBase_AcquireArbId()'></a>
***
### GLTextureBase.AcquireArbId() Method
Call to ensure this texture has an ARB texture ID
```csharp
public long AcquireArbId();
```
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  

Implements [AcquireArbId()](GLOFC.GL4.IGLTexture#GLOFC.GL4.IGLTexture.AcquireArbId() 'GLOFC.GL4.IGLTexture.AcquireArbId()')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Bind(int)'></a>
***
### GLTextureBase.Bind(int) Method
Bind texture to this binding point
```csharp
public void Bind(int bindingpoint);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Bind(int)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  

Implements [Bind(int)](GLOFC.GL4.IGLTexture#GLOFC.GL4.IGLTexture.Bind(int) 'GLOFC.GL4.IGLTexture.Bind(int)')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int)'></a>
***
### GLTextureBase.BindImage(int) Method
Bind Image to bindingpoint using level 0
```csharp
public void BindImage(int bindingpoint);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)'></a>
***
### GLTextureBase.BindImage(int, int, bool, int, TextureAccess, Nullable&lt;SizedInternalFormat&gt;) Method
Bind a single image level to specific bindingpoint for the purpose of reading and writing it from shaders  
           See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBindImageTexture.xhtml</href>
```csharp
public void BindImage(int bindingpoint, int level=0, bool layered=true, int layer=0, OpenTK.Graphics.OpenGL4.TextureAccess tx=OpenTK.Graphics.OpenGL4.TextureAccess.ReadWrite, System.Nullable<OpenTK.Graphics.OpenGL4.SizedInternalFormat> sioverride=null);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding point to bind to
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level of the texture to bind (z depth in 2dArray/3d bitmaps)
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_layered'></a>
`layered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Specifies whether a layered texture binding is to be established
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_layer'></a>
`layer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If layered is fALSE, specifies the layer of texture to be bound to the image unit. Ignored otherwise.
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_tx'></a>
`tx` [OpenTK.Graphics.OpenGL4.TextureAccess](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBindImageTexture.xhtml 'OpenTK.Graphics.OpenGL4.TextureAccess')  
Texture access
  
<a name='GLOFC_GL4_Textures_GLTextureBase_BindImage(int_int_bool_int_OpenTK_Graphics_OpenGL4_TextureAccess_System_Nullable_OpenTK_Graphics_OpenGL4_SizedInternalFormat_)_sioverride'></a>
`sioverride` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
If set, overrides the internal format
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)'></a>
***
### GLTextureBase.ClearImage(int, float, float, float, float) Method
Clear image to this color  
```csharp
public void ClearImage(int level, float red, float green, float blue, float alpha);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to clear
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)_red'></a>
`red` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Red value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)_green'></a>
`green` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Green value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)_blue'></a>
`blue` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Blue value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearImage(int_float_float_float_float)_alpha'></a>
`alpha` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha value, 0-1
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)'></a>
***
### GLTextureBase.ClearSubImage(int, int, int, int, int, int, int, float, float, float, float) Method
Clear part of an image  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClearTexSubImage.xhtml</href>
```csharp
public void ClearSubImage(int level, int x, int y, int z, int width, int height, int depth, float red, float green, float blue, float alpha);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to clear
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left edge
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Lower edge
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_z'></a>
`z` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Front of region
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to clear
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to clear
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Depth to clear
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_red'></a>
`red` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Red value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_green'></a>
`green` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Green value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_blue'></a>
`blue` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Blue value, 0-1
  
<a name='GLOFC_GL4_Textures_GLTextureBase_ClearSubImage(int_int_int_int_int_int_int_float_float_float_float)_alpha'></a>
`alpha` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha value, 0-1
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)'></a>
***
### GLTextureBase.CopyFrom(int, ImageTarget, int, int, int, int, int, int, int, int, int, int) Method
From any type of ImageTarget into this - All types  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyImageSubData.xhtml</href>
```csharp
public void CopyFrom(int srcid, OpenTK.Graphics.OpenGL4.ImageTarget srcTarget, int srcmiplevel, int sx, int sy, int sz, int dmiplevel, int dx, int dy, int dz, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_srcid'></a>
`srcid` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Texture or Renderbuffer source
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_srcTarget'></a>
`srcTarget` [OpenTK.Graphics.OpenGL4.ImageTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyImageSubData.xhtml 'OpenTK.Graphics.OpenGL4.ImageTarget')  
Source image type
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_srcmiplevel'></a>
`srcmiplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mipmap level to copy from
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_sx'></a>
`sx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Source X
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_sy'></a>
`sy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Source Y
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_sz'></a>
`sz` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Source Z level
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_dmiplevel'></a>
`dmiplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination mip level
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_dx'></a>
`dx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination X
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_dy'></a>
`dy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination Y
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_dz'></a>
`dz` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination Z (0 for 2D/1D
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination Width
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFrom(int_OpenTK_Graphics_OpenGL4_ImageTarget_int_int_int_int_int_int_int_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Destination Height
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)'></a>
***
### GLTextureBase.CopyFromReadFrameBuffer1d(int, int, int, int, int) Method
1D Textures from the bound read framebuffer (from x/y) into this texture at xoffset  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyTexSubImage2D.xhtml</href>
```csharp
public void CopyFromReadFrameBuffer1d(int miplevel, int xoffset, int x, int y, int width);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)_miplevel'></a>
`miplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Bottom corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer1d(int_int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to copy
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)'></a>
***
### GLTextureBase.CopyFromReadFrameBuffer2d(int, int, int, int, int, int, int) Method
2D Textures or 1D array from the bound read framebuffer (from x/y) into this texture at xoffset,yoffset  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyTexSubImage2D.xhtml</href>
```csharp
public void CopyFromReadFrameBuffer2d(int miplevel, int xoffset, int yoffset, int x, int y, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_miplevel'></a>
`miplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Bottom offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Bottom corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2d(int_int_int_int_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to copy
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)'></a>
***
### GLTextureBase.CopyFromReadFrameBuffer2da3d(int, int, int, int, int, int, int, int) Method
2D Arrays or 3D from the bound read framebuffer (from sx/sy) into this texture at x/y -2D Array or 3D  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCopyTexSubImage3D.xhtml</href>
```csharp
public void CopyFromReadFrameBuffer2da3d(int miplevel, int xoffset, int yoffset, int zoffset, int x, int y, int width, int height);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_miplevel'></a>
`miplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Bottom offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_zoffset'></a>
`zoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Depth offset to store in the texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Left corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Bottom corner to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to copy
  
<a name='GLOFC_GL4_Textures_GLTextureBase_CopyFromReadFrameBuffer2da3d(int_int_int_int_int_int_int_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to copy
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Dispose()'></a>
***
### GLTextureBase.Dispose() Method
Dispose of texture, will free bitmaps if owned
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)'></a>
***
### GLTextureBase.DrawText(string, Font, Color, Color, int, StringFormat, float) Method
Draw text into a texture 2D, 2D arrays and 3D  
```csharp
public void DrawText(string text, System.Drawing.Font font, System.Drawing.Color forecolor, System.Drawing.Color backcolor, int level, System.Drawing.StringFormat textformat=null, float backscale=1f);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text string
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore color
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_backcolor'></a>
`backcolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Back color
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level of the texture to bind (z depth in 2dArray/3d bitmaps). Use -1 for DepthIndex level bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Textformat
  
<a name='GLOFC_GL4_Textures_GLTextureBase_DrawText(string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_int_System_Drawing_StringFormat_float)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Scaling of backcolor across bitmap for gradient effects
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GenMipMapTextures()'></a>
***
### GLTextureBase.GenMipMapTextures() Method
Generate mip map textures 
```csharp
public void GenMipMapTextures();
```
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GetBitmap(int_bool)'></a>
***
### GLTextureBase.GetBitmap(int, bool) Method
Get a bitmap of a level  
```csharp
public System.Drawing.Bitmap GetBitmap(int level=0, bool inverty=false);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_GetBitmap(int_bool)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to return
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GetBitmap(int_bool)_inverty'></a>
`inverty` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If to inverty so the image is the standard windows way up (first is top) instead of openGL
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GetTextureImageAs_T_(OpenTK_Graphics_OpenGL4_PixelFormat_int_bool)'></a>
***
### GLTextureBase.GetTextureImageAs&lt;T&gt;(PixelFormat, int, bool) Method
Get a texture image in a speciic type.  Only floats or bytes are currently supported.  
Use inverty to correct for any inversion if your getting the data from a framebuffer texture - it appears to be inverted when written  
```csharp
public T[] GetTextureImageAs<T>(OpenTK.Graphics.OpenGL4.PixelFormat pxformatback=OpenTK.Graphics.OpenGL4.PixelFormat.Rgba, int level=0, bool inverty=false);
```
##### Type parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_GetTextureImageAs_T_(OpenTK_Graphics_OpenGL4_PixelFormat_int_bool)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_GetTextureImageAs_T_(OpenTK_Graphics_OpenGL4_PixelFormat_int_bool)_pxformatback'></a>
`pxformatback` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Return format.
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GetTextureImageAs_T_(OpenTK_Graphics_OpenGL4_PixelFormat_int_bool)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Image level
  
<a name='GLOFC_GL4_Textures_GLTextureBase_GetTextureImageAs_T_(OpenTK_Graphics_OpenGL4_PixelFormat_int_bool)_inverty'></a>
`inverty` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If to inverty so the image is the standard windows way up (first is top) instead of openGL
  
##### Returns
[T](GL4.Textures.GLTextureBase#GLOFC.GL4.Textures.GLTextureBase.GetTextureImageAs.T.(OpenTK.Graphics.OpenGL4.PixelFormat.int.bool).T 'GLOFC.GL4.Textures.GLTextureBase.GetTextureImageAs&lt;T&gt;(OpenTK.Graphics.OpenGL4.PixelFormat, int, bool).T')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of selected type
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)'></a>
***
### GLTextureBase.LoadBitmap(Bitmap, int, bool, int, ContentAlignment) Method
Load a bitmap into a level of the texture for 2D, 2D arrays and 3D  
You must have called CreateTexture before, allows bitmaps to be loaded individually.  
```csharp
public void LoadBitmap(System.Drawing.Bitmap bmp, int level, bool ownbmp=false, int bmpmipmaplevels=1, System.Drawing.ContentAlignment alignment=System.Drawing.ContentAlignment.TopLeft);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap to load
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store it in. Use level = -1 for 2d Textures.
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)_ownbmp'></a>
`ownbmp` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Class will own the bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)_bmpmipmaplevels'></a>
`bmpmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels in bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadBitmap(System_Drawing_Bitmap_int_bool_int_System_Drawing_ContentAlignment)_alignment'></a>
`alignment` [System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')  
Load into texture with this alignment, it bitmap is smaller than texture. Only for mipmaplevel = 0.  Use only for autogenerated mipmaps or no mip maps
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadNextBitmap(System_Drawing_Bitmap_bool_int)'></a>
***
### GLTextureBase.LoadNextBitmap(Bitmap, bool, int) Method
Load bitmap into next empty level, determined by DepthIndex  
```csharp
public void LoadNextBitmap(System.Drawing.Bitmap bmp, bool ownbmp=false, int bmpmipmaplevels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadNextBitmap(System_Drawing_Bitmap_bool_int)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadNextBitmap(System_Drawing_Bitmap_bool_int)_ownbmp'></a>
`ownbmp` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Class will own the bitmap
  
<a name='GLOFC_GL4_Textures_GLTextureBase_LoadNextBitmap(System_Drawing_Bitmap_bool_int)_bmpmipmaplevels'></a>
`bmpmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels in bitmap
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapHeight(System_Drawing_Bitmap_int)'></a>
***
### GLTextureBase.MipMapHeight(Bitmap, int) Method
Get mip map height of image
```csharp
public static int MipMapHeight(System.Drawing.Bitmap map, int bitmapmipmaplevels);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapHeight(System_Drawing_Bitmap_int)_map'></a>
`map` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapHeight(System_Drawing_Bitmap_int)_bitmapmipmaplevels'></a>
`bitmapmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapLevel(int_int)'></a>
***
### GLTextureBase.MipMapLevel(int, int) Method
Control mip map level 
```csharp
public void MipMapLevel(int basev, int max);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapLevel(int_int)_basev'></a>
`basev` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_MipMapLevel(int_int)_max'></a>
`max` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetMinMagFilter(OpenTK_Graphics_OpenGL4_All_OpenTK_Graphics_OpenGL4_All)'></a>
***
### GLTextureBase.SetMinMagFilter(All, All) Method
Set Min Mag filter on texture  
```csharp
public void SetMinMagFilter(OpenTK.Graphics.OpenGL4.All minfilter=OpenTK.Graphics.OpenGL4.All.LinearMipmapLinear, OpenTK.Graphics.OpenGL4.All maxfilter=OpenTK.Graphics.OpenGL4.All.Linear);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_SetMinMagFilter(OpenTK_Graphics_OpenGL4_All_OpenTK_Graphics_OpenGL4_All)_minfilter'></a>
`minfilter` [OpenTK.Graphics.OpenGL4.All](https://docs.microsoft.com/en-us/dotnet/api/opentk.graphics.es30.all 'OpenTK.Graphics.OpenGL4.All')  
Min filter (default LinearMipmapLinear)
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetMinMagFilter(OpenTK_Graphics_OpenGL4_All_OpenTK_Graphics_OpenGL4_All)_maxfilter'></a>
`maxfilter` [OpenTK.Graphics.OpenGL4.All](https://docs.microsoft.com/en-us/dotnet/api/opentk.graphics.es30.all 'OpenTK.Graphics.OpenGL4.All')  
Max filter (default Linear)
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetMinMagLinear()'></a>
***
### GLTextureBase.SetMinMagLinear() Method
Set Min Mag filter to linear 
```csharp
public void SetMinMagLinear();
```
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode)'></a>
***
### GLTextureBase.SetSamplerMode(TextureWrapMode) Method
Set the sampler mode (GL_CLAMP_TO_EDGE, GL_CLAMP_TO_BORDER, GL_MIRRORED_REPEAT, GL_REPEAT, or GL_MIRROR_CLAMP_TO_EDGE) (Use OpenTK names)   
```csharp
public void SetSamplerMode(OpenTK.Graphics.OpenGL4.TextureWrapMode s);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode)_s'></a>
`s` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap width
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)'></a>
***
### GLTextureBase.SetSamplerMode(TextureWrapMode, TextureWrapMode) Method
Set the sampler mode (GL_CLAMP_TO_EDGE, GL_CLAMP_TO_BORDER, GL_MIRRORED_REPEAT, GL_REPEAT, or GL_MIRROR_CLAMP_TO_EDGE) (Use OpenTK names)   
```csharp
public void SetSamplerMode(OpenTK.Graphics.OpenGL4.TextureWrapMode s, OpenTK.Graphics.OpenGL4.TextureWrapMode t);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)_s'></a>
`s` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap width
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap height
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)'></a>
***
### GLTextureBase.SetSamplerMode(TextureWrapMode, TextureWrapMode, TextureWrapMode) Method
Set the sampler mode (GL_CLAMP_TO_EDGE, GL_CLAMP_TO_BORDER, GL_MIRRORED_REPEAT, GL_REPEAT, or GL_MIRROR_CLAMP_TO_EDGE) (Use OpenTK names)   
```csharp
public void SetSamplerMode(OpenTK.Graphics.OpenGL4.TextureWrapMode s, OpenTK.Graphics.OpenGL4.TextureWrapMode t, OpenTK.Graphics.OpenGL4.TextureWrapMode r);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)_s'></a>
`s` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap width
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap height
  
<a name='GLOFC_GL4_Textures_GLTextureBase_SetSamplerMode(OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode_OpenTK_Graphics_OpenGL4_TextureWrapMode)_r'></a>
`r` [OpenTK.Graphics.OpenGL4.TextureWrapMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexParameter.xhtml 'OpenTK.Graphics.OpenGL4.TextureWrapMode')  
Texture wrap depth
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)'></a>
***
### GLTextureBase.Store1d(int, int, int, float[], PixelFormat) Method
1D store pixels in float array into the texture.  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store1d(int level, int xoffset, int width, float[] array, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat=OpenTK.Graphics.OpenGL4.PixelFormat.Bgra);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_array'></a>
`array` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)'></a>
***
### GLTextureBase.Store1d(int, int, int, PixelFormat, PixelType, IntPtr) Method
1D store pixels pointed to by Ptr into the texture  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store1d(int level, int xoffset, int width, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat, OpenTK.Graphics.OpenGL4.PixelType pixeltype, System.IntPtr ptr);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixeltype'></a>
`pixeltype` [OpenTK.Graphics.OpenGL4.PixelType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelType')  
Pixel Type
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store1d(int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_ptr'></a>
`ptr` [System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')  
Pointer to data
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)'></a>
***
### GLTextureBase.Store2d(int, int, int, int, int, float[], PixelFormat) Method
2D or 1D Array store pixels pointed to by Ptr into the texture  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store2d(int level, int xoffset, int yoffset, int width, int height, float[] array, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat=OpenTK.Graphics.OpenGL4.PixelFormat.Bgra);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_array'></a>
`array` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of floats
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)'></a>
***
### GLTextureBase.Store2d(int, int, int, int, int, PixelFormat, PixelType, IntPtr) Method
2D or 1D Array store pixels pointed to by Ptr into the texture  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store2d(int level, int xoffset, int yoffset, int width, int height, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat, OpenTK.Graphics.OpenGL4.PixelType pixeltype, System.IntPtr ptr);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixeltype'></a>
`pixeltype` [OpenTK.Graphics.OpenGL4.PixelType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelType')  
Pixel Type
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2d(int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_ptr'></a>
`ptr` [System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')  
Pointer to data
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)'></a>
***
### GLTextureBase.Store2da3d(int, int, int, int, int, int, int, float[], PixelFormat) Method
3D or 2D Array store pixels pointed to by Ptr into the texture  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store2da3d(int level, int xoffset, int yoffset, int zoffset, int width, int height, int depth, float[] array, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat=OpenTK.Graphics.OpenGL4.PixelFormat.Bgra);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_zoffset'></a>
`zoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Depth to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_array'></a>
`array` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of floats
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_float___OpenTK_Graphics_OpenGL4_PixelFormat)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)'></a>
***
### GLTextureBase.Store2da3d(int, int, int, int, int, int, int, PixelFormat, PixelType, IntPtr) Method
3D or 2D Array store pixels pointed to by Ptr into the texture  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexSubImage1D.xhtml</href>
```csharp
public void Store2da3d(int level, int xoffset, int yoffset, int zoffset, int width, int height, int depth, OpenTK.Graphics.OpenGL4.PixelFormat pixelformat, OpenTK.Graphics.OpenGL4.PixelType pixeltype, System.IntPtr ptr);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Level to store data into
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_xoffset'></a>
`xoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_yoffset'></a>
`yoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_zoffset'></a>
`zoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into texture
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Depth to store
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixelformat'></a>
`pixelformat` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
Pixel format
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_pixeltype'></a>
`pixeltype` [OpenTK.Graphics.OpenGL4.PixelType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelType')  
Pixel Type
  
<a name='GLOFC_GL4_Textures_GLTextureBase_Store2da3d(int_int_int_int_int_int_int_OpenTK_Graphics_OpenGL4_PixelFormat_OpenTK_Graphics_OpenGL4_PixelType_System_IntPtr)_ptr'></a>
`ptr` [System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')  
Pointer to data
  
  
