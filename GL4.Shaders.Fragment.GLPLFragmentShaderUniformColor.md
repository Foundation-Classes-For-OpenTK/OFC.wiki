##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderUniformColor Class
Pipeline shader, uniform decides colour, use GLRenderDataTranslationRotationColour or similar to set the uniform on a per draw basis  
```csharp
public class GLPLFragmentShaderUniformColor : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderUniformColor  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderUniformColor_GLPLFragmentShaderUniformColor(int_bool)'></a>
***
### GLPLFragmentShaderUniformColor.GLPLFragmentShaderUniformColor(int, bool) Constructor
Constructor  
Requires:  
     uniform : vec4 of colour  
```csharp
public GLPLFragmentShaderUniformColor(int uniform=25, bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderUniformColor_GLPLFragmentShaderUniformColor(int_bool)_uniform'></a>
`uniform` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Uniform number to get colour from
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderUniformColor_GLPLFragmentShaderUniformColor(int_bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Make it saveable
  
  
