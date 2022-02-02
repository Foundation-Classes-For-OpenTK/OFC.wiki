##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTexture2DIndexed Class
Shader for a 2D Array texture bound using instance to pick between them. Use with GLVertexShaderTextureMatrixTransform  
discard if alpha is too small or replace with colour  
```csharp
public class GLPLFragmentShaderTexture2DIndexed : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTexture2DIndexed  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed_GLPLFragmentShaderTexture2DIndexed(int_int_bool_System_Nullable_System_Drawing_Color_)'></a>
***
### GLPLFragmentShaderTexture2DIndexed.GLPLFragmentShaderTexture2DIndexed(int, int, bool, Nullable&lt;Color&gt;) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord  
     location 2 : vs_in.vs_instance - instance id to pick texture (added by offset in constructor)E.   
     location 3 : alpha (if alpha blend enabled) float  
     tex binding : textureObject : 2D Array texture  
```csharp
public GLPLFragmentShaderTexture2DIndexed(int offset, int binding=1, bool alphablend=false, System.Nullable<System.Drawing.Color> alphazerocolour=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed_GLPLFragmentShaderTexture2DIndexed(int_int_bool_System_Nullable_System_Drawing_Color_)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Ofsset into texture array as base
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed_GLPLFragmentShaderTexture2DIndexed(int_int_bool_System_Nullable_System_Drawing_Color_)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Texture binding point
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed_GLPLFragmentShaderTexture2DIndexed(int_int_bool_System_Nullable_System_Drawing_Color_)_alphablend'></a>
`alphablend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Allows alpha to be passed from the vertex shader to this
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed_GLPLFragmentShaderTexture2DIndexed(int_int_bool_System_Nullable_System_Drawing_Color_)_alphazerocolour'></a>
`alphazerocolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Allows a default colour to show for zero alpha samples
  
  
