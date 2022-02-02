##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTextureOffset Class
Shader for a 2D texture bound with a variable texture offset  
```csharp
public class GLPLFragmentShaderTextureOffset : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTextureOffset  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset_GLPLFragmentShaderTextureOffset(int)'></a>
***
### GLPLFragmentShaderTextureOffset.GLPLFragmentShaderTextureOffset(int) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord  
     tex binding X : textureObject : 2D texture  
Pipeline shader, Co-ords are from a triangle strip  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord   
     tex binding 1 : textureObject : 2D array texture of two bitmaps, 0 and 1.  
     location 24 : uniform of texture offset (written by start automatically)  
```csharp
public GLPLFragmentShaderTextureOffset(int binding=1);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset_GLPLFragmentShaderTextureOffset(int)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Tex binding
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset_TexOffset'></a>
***
### GLPLFragmentShaderTextureOffset.TexOffset Property
Texture offset 0-1 
```csharp
public OpenTK.Vector2 TexOffset { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLFragmentShaderTextureOffset.Start(GLMatrixCalc) Method
Start shader
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
