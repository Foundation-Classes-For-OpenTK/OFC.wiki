##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTexture2DDiscard Class
Shader for a 2D array texture with discard  
```csharp
public class GLPLFragmentShaderTexture2DDiscard : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTexture2DDiscard  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DDiscard_GLPLFragmentShaderTexture2DDiscard(int_System_Nullable_System_Drawing_Color_)'></a>
***
### GLPLFragmentShaderTexture2DDiscard.GLPLFragmentShaderTexture2DDiscard(int, Nullable&lt;Color&gt;) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord  
     location 1 : flat in imageno to select, less than 0 discard  
     texture : 2D texture bound on binding point  
```csharp
public GLPLFragmentShaderTexture2DDiscard(int binding=1, System.Nullable<System.Drawing.Color> alphazerocolour=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DDiscard_GLPLFragmentShaderTexture2DDiscard(int_System_Nullable_System_Drawing_Color_)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding of texture
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DDiscard_GLPLFragmentShaderTexture2DDiscard(int_System_Nullable_System_Drawing_Color_)_alphazerocolour'></a>
`alphazerocolour` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Allows a default colour to show for low alpha samples
  
  
