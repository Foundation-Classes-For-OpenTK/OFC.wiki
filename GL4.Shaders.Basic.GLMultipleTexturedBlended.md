##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Basic](GLOFC-Class-List#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLMultipleTexturedBlended Class
Shader, allows blending of multiple images, and selection of image base through matrix/position  
instanced position.  Allows you to throw multiple blending differing images at random positions and common rotations.  
```csharp
public class GLMultipleTexturedBlended : GLOFC.GL4.Shaders.GLShaderStandard
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderStandard](GLOFC_GL4_Shaders_GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard') &#129106; GLMultipleTexturedBlended  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_GLMultipleTexturedBlended(bool_int)'></a>
***
### GLMultipleTexturedBlended.GLMultipleTexturedBlended(bool, int) Constructor
Constructor. Matrix determines if using matrix or vector4 for position. Blendimages gives the number of images to blend, 0 for not   
           Requires:  
           0 : vec4 of model positions (w not read)  
           1 : vec2 of texture positions  
           2 : vec4 of instance positions w = image to display, -1 disable  
           
```csharp
public GLMultipleTexturedBlended(bool matrix, int blendimages);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_GLMultipleTexturedBlended(bool_int)_matrix'></a>
`matrix` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_GLMultipleTexturedBlended(bool_int)_blendimages'></a>
`blendimages` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_Blend'></a>
***
### GLMultipleTexturedBlended.Blend Property
Blending amount. from 0 to BlendImages-0.0001  
```csharp
public float Blend { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_BlendImages'></a>
***
### GLMultipleTexturedBlended.BlendImages Property
Number of images to blend  
```csharp
public int BlendImages { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_CommonTransform'></a>
***
### GLMultipleTexturedBlended.CommonTransform Property
Common Transform.  Only use this for rotation - position set by object data  
```csharp
public GLOFC.GL4.GLRenderDataTranslationRotation CommonTransform { get; set; }
```
##### Property Value
[GLRenderDataTranslationRotation](GL4.GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLMultipleTexturedBlended.Start(GLMatrixCalc) Method
Start shader  
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
