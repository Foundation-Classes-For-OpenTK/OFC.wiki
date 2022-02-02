##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Tesselation](GLOFC-Class-List#GLOFC_GL4_Shaders_Tesselation 'GLOFC.GL4.Shaders.Tesselation')
***
### GLPLTesselationEvaluateSinewave Class
Shader, Tesselation Evaluation, with sinewave  
```csharp
public class GLPLTesselationEvaluateSinewave : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLTesselationEvaluateSinewave  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_GLPLTesselationEvaluateSinewave(float_float)'></a>
***
### GLPLTesselationEvaluateSinewave.GLPLTesselationEvaluateSinewave(float, float) Constructor
Constructor  
Requires:  
    gl_in  
    1: tcs_worldposinstance - w holds the image no. image no bit16 = don't animate.  
    2: tcs_instance  
Output:  
    0: vs_textureCoordinate  
    1: imageno - from w in tcs_worldposinstance  
     2: instance number from first vertex of primitive  
```csharp
public GLPLTesselationEvaluateSinewave(float amplitude, float repeats);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_GLPLTesselationEvaluateSinewave(float_float)_amplitude'></a>
`amplitude` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Amplitude of sinewave
  
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_GLPLTesselationEvaluateSinewave(float_float)_repeats'></a>
`repeats` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Number of repeats across the object
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_Phase'></a>
***
### GLPLTesselationEvaluateSinewave.Phase Property
Phase, 0-1, use this to animate the sinewave 
```csharp
public float Phase { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLTesselationEvaluateSinewave.Start(GLMatrixCalc) Method
Start shader
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
