##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTexture2DBlend Class
Shader, 2d texture array (0,1), 2d co-ords, with blend between them via a uniform  
```csharp
public class GLPLFragmentShaderTexture2DBlend : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTexture2DBlend  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend_GLPLFragmentShaderTexture2DBlend(int)'></a>
***
### GLPLFragmentShaderTexture2DBlend.GLPLFragmentShaderTexture2DBlend(int) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord  
     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.  
     location 30 : uniform float blend between the two texture  
```csharp
public GLPLFragmentShaderTexture2DBlend(int binding=1);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend_GLPLFragmentShaderTexture2DBlend(int)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Tex binding number
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend_Blend'></a>
***
### GLPLFragmentShaderTexture2DBlend.Blend Property
Blend percent between images 
```csharp
public float Blend { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLFragmentShaderTexture2DBlend.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
