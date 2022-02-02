##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLTexture3D Class
3 Dimensional array texture. 3d arrays interpolate between z pixels  
```csharp
public class GLTexture3D : GLOFC.GL4.Textures.GLTextureBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLTextureBase](GLOFC_GL4_Textures_GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') &#129106; GLTexture3D  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLTexture3D.GLTexture3D(int, int, int, SizedInternalFormat, int) Constructor
Create a 3D texture  
```csharp
public GLTexture3D(int width, int height, int depth, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int wantedmipmaplevels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture3D_GLTexture3D(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)'></a>
***
### GLTexture3D.CreateOrUpdateTexture(int, int, int, SizedInternalFormat, int, int, bool) Method
Create of update the texture with a new size and format  
You can call as many times to create textures. Only creates one if required  
mipmaplevels does not apply if multisample > 0   
Rgba8 is the normal one to pick  
```csharp
public void CreateOrUpdateTexture(int width, int height, int depth, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int wantedmipmaplevels=1, int multisample=0, bool fixedmultisampleloc=false);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_multisample'></a>
`multisample` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Multisample count, normally 0
  
<a name='GLOFC_GL4_Textures_GLTexture3D_CreateOrUpdateTexture(int_int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool)_fixedmultisampleloc'></a>
`fixedmultisampleloc` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Fix multisample positions in the same place for all texel in image
  
  
