##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTextureTriStrip Class
Shader, Co-ords are from a triangle strip, with a vertexid which must be modulo 4 aligned for the first primitive.   
vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)  
```csharp
public class GLPLFragmentShaderTextureTriStrip : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTextureTriStrip  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip_GLPLFragmentShaderTextureTriStrip(int)'></a>
***
### GLPLFragmentShaderTextureTriStrip.GLPLFragmentShaderTextureTriStrip(int) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord   
     location 2 : flat in vertexid, used to work out the primitive.  vertex's id starts must be module 4 aligned  
     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.  
     location 24 : uniform of texture offset (written by start automatically)  
```csharp
public GLPLFragmentShaderTextureTriStrip(int binding=1);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip_GLPLFragmentShaderTextureTriStrip(int)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding point of texture
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip_TexOffset'></a>
***
### GLPLFragmentShaderTextureTriStrip.TexOffset Property
Offset into texture, 0-1 
```csharp
public OpenTK.Vector2 TexOffset { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLFragmentShaderTextureTriStrip.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
