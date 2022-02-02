##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLTexture2DArray Class
2 Dimensional array texture. 2d arrays do not interpolate between z pixels, unlike 3d textures  
```csharp
public class GLTexture2DArray : GLOFC.GL4.Textures.GLTextureBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLTextureBase](GLOFC_GL4_Textures_GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') &#129106; GLTexture2DArray  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray()'></a>
***
### GLTexture2DArray.GLTexture2DArray() Constructor
Constructor 
```csharp
public GLTexture2DArray();
```
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLTexture2DArray.GLTexture2DArray(int, int, int, SizedInternalFormat, int) Constructor
Create a texture  
```csharp
public GLTexture2DArray(int width, int height, int depth, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int wantedmipmaplevels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)'></a>
***
### GLTexture2DArray.GLTexture2DArray(Bitmap[], SizedInternalFormat, int, int, bool, Nullable&lt;Size&gt;, ContentAlignment) Constructor
Construct a texture from bitmaps. Bitmap 0 gives the common width/height of the image.  
```csharp
public GLTexture2DArray(System.Drawing.Bitmap[] bmps, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int bmpmipmaplevels=1, int wantedmipmaplevels=1, bool ownbmp=false, System.Nullable<System.Drawing.Size> texturesize=null, System.Drawing.ContentAlignment alignment=System.Drawing.ContentAlignment.TopLeft);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_bmps'></a>
`bmps` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of Bitmaps
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_bmpmipmaplevels'></a>
`bmpmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels in bitmap
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_ownbmp'></a>
`ownbmp` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Class will own the bitmap
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_texturesize'></a>
`texturesize` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional size of texture, set to force the texture size (otherwise based on bmps[0])
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_GLTexture2DArray(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_alignment'></a>
`alignment` [System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')  
Load into texture with this alignment, it bitmap is smaller than texture. Only for mipmaplevel = 0.  Use only for autogenerated mipmaps or no mip maps
  
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)'></a>
***
### GLTexture2DArray.CreateLoadBitmaps(Bitmap[], SizedInternalFormat, int, int, bool, Nullable&lt;Size&gt;, ContentAlignment) Method
Load from bitmaps. Bitmap 0 gives the common width/height of the image.  
You can reload the bitmap, it will create a new Texture if required.   
Bitmaps array can be sparse will null entries if you don't want to use that level.   
```csharp
public void CreateLoadBitmaps(System.Drawing.Bitmap[] bmps, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int bmpmipmaplevels=1, int wantedmipmaplevels=1, bool ownbmp=false, System.Nullable<System.Drawing.Size> texturesize=null, System.Drawing.ContentAlignment alignment=System.Drawing.ContentAlignment.TopLeft);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_bmps'></a>
`bmps` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of Bitmaps
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_bmpmipmaplevels'></a>
`bmpmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels in bitmap
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_ownbmp'></a>
`ownbmp` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Class will own the bitmap
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_texturesize'></a>
`texturesize` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional size of texture, set to force the texture size (otherwise based on bmps[0])
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateLoadBitmaps(System_Drawing_Bitmap___OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Nullable_System_Drawing_Size__System_Drawing_ContentAlignment)_alignment'></a>
`alignment` [System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')  
Load into texture with this alignment, it bitmap is smaller than texture. Only for mipmaplevel = 0.  Use only for autogenerated mipmaps or no mip maps
  
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)'></a>
***
### GLTexture2DArray.CreateOrUpdateTexture(int, int, int, SizedInternalFormat, int, int, bool) Method
Create of update the texture with a new size and format  
You can call as many times to create textures. Only creates one if required  
mipmaplevels does not apply if multisample > 0   
Rgba8 is the normal one to pick  
```csharp
public void CreateOrUpdateTexture(int width, int height, int depth, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int wantedmipmaplevels=1, int multisample=0, bool fixedmultisampleloc=false);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_multisample'></a>
`multisample` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Multisample count, normally 0
  
<a name='GLOFC_GL4_Textures_GLTexture2DArray_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_fixedmultisampleloc'></a>
`fixedmultisampleloc` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Fix multisample positions in the same place for all texel in image
  
  
