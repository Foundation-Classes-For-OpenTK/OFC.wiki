##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLTexture1DArray Class
1 Dimensional array texture.   
```csharp
public class GLTexture1DArray : GLOFC.GL4.Textures.GLTextureBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLTextureBase](GLOFC_GL4_Textures_GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') &#129106; GLTexture1DArray  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLTexture1DArray_GLTexture1DArray()'></a>
***
### GLTexture1DArray.GLTexture1DArray() Constructor
Constructor 
```csharp
public GLTexture1DArray();
```
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLTexture1DArray_CreateOrUpdateTexture(int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLTexture1DArray.CreateOrUpdateTexture(int, int, SizedInternalFormat, int) Method
Create of update the texture with a new size and format  
You can call as many times to create textures. Only creates one if required  
Rgba8 is the normal one to pick  
```csharp
public void CreateOrUpdateTexture(int width, int depth, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int wantedmipmaplevels=1);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLTexture1DArray_CreateOrUpdateTexture(int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of texture
  
<a name='GLOFC_GL4_Textures_GLTexture1DArray_CreateOrUpdateTexture(int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of levels of texture
  
<a name='GLOFC_GL4_Textures_GLTexture1DArray_CreateOrUpdateTexture(int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Internal format, see InternalFormat in Texture base class
  
<a name='GLOFC_GL4_Textures_GLTexture1DArray_CreateOrUpdateTexture(int_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_wantedmipmaplevels'></a>
`wantedmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels wanted in texture
  
  
