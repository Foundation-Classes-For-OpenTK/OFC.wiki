##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Fragment](index#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTexture2DIndexedMulti Class
Shader for an array of 2D Array textures.  
vs_instance input is used to pick array and 2d depth image  
Discard if small alpha  
Use with GLVertexShaderTextureMatrixTransform  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord  
     location 2 : vs_in.vs_instance - instance id/texture offset.   
                 bits 0..15 = image index in texture array, bits 16.. texture array to pick   
     location 3 : alpha (if alpha blend enabled) float  
     tex binding [N..] : textureObject : 2D textures, multiple ones. select  
```csharp
public class GLPLFragmentShaderTexture2DIndexedMulti : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTexture2DIndexedMulti  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexedMulti_GLPLFragmentShaderTexture2DIndexedMulti(int_int_bool_int)'></a>
***
### GLPLFragmentShaderTexture2DIndexedMulti.GLPLFragmentShaderTexture2DIndexedMulti(int, int, bool, int) Constructor
Constructor.   
```csharp
public GLPLFragmentShaderTexture2DIndexedMulti(int offset, int binding=1, bool alphablend=false, int maxtextures=16);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexedMulti_GLPLFragmentShaderTexture2DIndexedMulti(int_int_bool_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Image offset in all texture array to start from
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexedMulti_GLPLFragmentShaderTexture2DIndexedMulti(int_int_bool_int)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Texture binding start for first of the 2D Textures bound
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexedMulti_GLPLFragmentShaderTexture2DIndexedMulti(int_int_bool_int)_alphablend'></a>
`alphablend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Alpha blend enable, allow alpha to be passed from vertex shader to this shader
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexedMulti_GLPLFragmentShaderTexture2DIndexedMulti(int_int_bool_int)_maxtextures'></a>
`maxtextures` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
No of textures. Note 16 is the opengl minimum textures supported
  
  
