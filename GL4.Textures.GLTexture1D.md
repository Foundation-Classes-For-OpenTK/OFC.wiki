##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLTexture1D Class
1 Dimensional texture  
```csharp
public class GLTexture1D : GLOFC.GL4.Textures.GLTextureBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLTextureBase](GLOFC_GL4_Textures_GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') &#129106; GLTexture1D  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLTexture1D_GLTexture1D()'></a>
***
### GLTexture1D.GLTexture1D() Constructor
Constructor 
```csharp
public GLTexture1D();
```
  
<a name='GLOFC_GL4_Textures_GLTexture1D_GLTexture1D(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLTexture1D.GLTexture1D(int, SizedInternalFormat, int) Constructor
Constructor  
```csharp
public GLTexture1D(int width, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int levels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture1D_GLTexture1D(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width
  
<a name='GLOFC_GL4_Textures_GLTexture1D_GLTexture1D(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture1D_GLTexture1D(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_levels'></a>
`levels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of this texture
  
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLTexture1D_CreateOrUpdateTexture(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLTexture1D.CreateOrUpdateTexture(int, SizedInternalFormat, int) Method
Create or update the texture with a new size and format  
```csharp
public void CreateOrUpdateTexture(int width, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int levels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture1D_CreateOrUpdateTexture(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width
  
<a name='GLOFC_GL4_Textures_GLTexture1D_CreateOrUpdateTexture(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture1D_CreateOrUpdateTexture(int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_levels'></a>
`levels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of this texture
  
  
