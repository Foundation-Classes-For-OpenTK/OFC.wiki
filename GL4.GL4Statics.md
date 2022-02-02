##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GL4Statics Class
GL4 Statics functions are specific functions for GL4.  Some of these are used by the render state so you don't have to control them manually.  
```csharp
public static class GL4Statics
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GL4Statics  
***
# Methods
<a name='GLOFC_GL4_GL4Statics_DrawElementsRestartValue(OpenTK_Graphics_OpenGL4_DrawElementsType)'></a>
***
### GL4Statics.DrawElementsRestartValue(DrawElementsType) Method
Return nominal restart value given a DrawElementsType 
```csharp
public static uint DrawElementsRestartValue(OpenTK.Graphics.OpenGL4.DrawElementsType t);
```
##### Parameters
<a name='GLOFC_GL4_GL4Statics_DrawElementsRestartValue(OpenTK_Graphics_OpenGL4_DrawElementsType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.DrawElementsType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElementsIndirect.xhtml 'OpenTK.Graphics.OpenGL4.DrawElementsType')  
  
##### Returns
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_GL4Statics_DrawElementsTypeFromMaxEID(uint)'></a>
***
### GL4Statics.DrawElementsTypeFromMaxEID(uint) Method
Return DrawElementsType (Byte/Short/Uint) given maximum ID 
```csharp
public static OpenTK.Graphics.OpenGL4.DrawElementsType DrawElementsTypeFromMaxEID(uint eid);
```
##### Parameters
<a name='GLOFC_GL4_GL4Statics_DrawElementsTypeFromMaxEID(uint)_eid'></a>
`eid` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
##### Returns
[OpenTK.Graphics.OpenGL4.DrawElementsType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElementsIndirect.xhtml 'OpenTK.Graphics.OpenGL4.DrawElementsType')  
  
<a name='GLOFC_GL4_GL4Statics_ElementsPerPixel(OpenTK_Graphics_OpenGL4_PixelFormat)'></a>
***
### GL4Statics.ElementsPerPixel(PixelFormat) Method
Given a PixelFormat how many elements are in it (1-4) 
```csharp
public static int ElementsPerPixel(OpenTK.Graphics.OpenGL4.PixelFormat pxformatback);
```
##### Parameters
<a name='GLOFC_GL4_GL4Statics_ElementsPerPixel(OpenTK_Graphics_OpenGL4_PixelFormat)_pxformatback'></a>
`pxformatback` [OpenTK.Graphics.OpenGL4.PixelFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexImage2D.xhtml 'OpenTK.Graphics.OpenGL4.PixelFormat')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxFragmentTextures()'></a>
***
### GL4Statics.GetMaxFragmentTextures() Method
Return maximum number of fragment textures per draw 
```csharp
public static int GetMaxFragmentTextures();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxTextureDepth()'></a>
***
### GL4Statics.GetMaxTextureDepth() Method
Return maximum number of array textures per draw 
```csharp
public static int GetMaxTextureDepth();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBlockSize()'></a>
***
### GL4Statics.GetMaxUniformBlockSize() Method
Return from GL maximum Uniform Block Size 
```csharp
public static int GetMaxUniformBlockSize();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)'></a>
***
### GL4Statics.GetMaxUniformBuffers(int, int, int, int, int) Method
Return from GL maximum Uniform Buffers for vertex, fragmand, geo, tess control, tess eval 
```csharp
public static void GetMaxUniformBuffers(out int vertex, out int fragment, out int geo, out int tesscontrol, out int tesseval);
```
##### Parameters
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)_vertex'></a>
`vertex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)_fragment'></a>
`fragment` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)_geo'></a>
`geo` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)_tesscontrol'></a>
`tesscontrol` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxUniformBuffers(int_int_int_int_int)_tesseval'></a>
`tesseval` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxVertexAndFragmentTexturesCombined()'></a>
***
### GL4Statics.GetMaxVertexAndFragmentTexturesCombined() Method
Return maximum number of vertex and fragment textures per draw 
```csharp
public static int GetMaxVertexAndFragmentTexturesCombined();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GL4Statics_GetMaxVertexAttribs()'></a>
***
### GL4Statics.GetMaxVertexAttribs() Method
Return maximum number of vertex attributes per draw 
```csharp
public static int GetMaxVertexAttribs();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
