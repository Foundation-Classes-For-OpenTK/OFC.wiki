##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderTextureTriStripColorReplace Class
Shader, Triangle strip co-ords, vertexid which must be modulo 4 aligned  
vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)  
With colour replace, and eye distance option to set all pixels to color replace  
```csharp
public class GLPLFragmentShaderTextureTriStripColorReplace : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderTextureTriStripColorReplace  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_GLPLFragmentShaderTextureTriStripColorReplace(int_System_Drawing_Color_float)'></a>
***
### GLPLFragmentShaderTextureTriStripColorReplace.GLPLFragmentShaderTextureTriStripColorReplace(int, Color, float) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord   
     location 2 : flat in vertexid, used to work out the primitive.  vertex's id starts must be module 4 aligned  
     location 3 : colour for the replacement value  
     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.  
     location 24 : uniform of texture offset (written by start automatically)  
```csharp
public GLPLFragmentShaderTextureTriStripColorReplace(int binding, System.Drawing.Color replace, float eyedistancetomakealllcolorreplace=0f);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_GLPLFragmentShaderTextureTriStripColorReplace(int_System_Drawing_Color_float)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Texture binding point
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_GLPLFragmentShaderTextureTriStripColorReplace(int_System_Drawing_Color_float)_replace'></a>
`replace` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Colour to replace with replacement colour from location 3
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_GLPLFragmentShaderTextureTriStripColorReplace(int_System_Drawing_Color_float)_eyedistancetomakealllcolorreplace'></a>
`eyedistancetomakealllcolorreplace` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
if non zero, eye distance above which all pixels become location 3
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_TexOffset'></a>
***
### GLPLFragmentShaderTextureTriStripColorReplace.TexOffset Property
Tex Offset, 0-1 
```csharp
public OpenTK.Vector2 TexOffset { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLFragmentShaderTextureTriStripColorReplace.Start(GLMatrixCalc) Method
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
