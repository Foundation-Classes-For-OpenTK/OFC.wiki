##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Basic](GLOFC-Class-List#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLTesselationShaderSinewave Class
Shader, with tesselation, and Y change in amp using sin   
```csharp
public class GLTesselationShaderSinewave : GLOFC.GL4.Shaders.GLShaderStandard
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderStandard](GLOFC_GL4_Shaders_GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard') &#129106; GLTesselationShaderSinewave  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_GLTesselationShaderSinewave(float_float_float)'></a>
***
### GLTesselationShaderSinewave.GLTesselationShaderSinewave(float, float, float) Constructor
Constructor  
Requires  
0 : Vertex positions  
```csharp
public GLTesselationShaderSinewave(float tesselation, float amplitude, float repeats);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_GLTesselationShaderSinewave(float_float_float)_tesselation'></a>
`tesselation` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Tesselation amount
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_GLTesselationShaderSinewave(float_float_float)_amplitude'></a>
`amplitude` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Amplitude value
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_GLTesselationShaderSinewave(float_float_float)_repeats'></a>
`repeats` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Repeats across object
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_Phase'></a>
***
### GLTesselationShaderSinewave.Phase Property
Phase of tesselation, in radians  
```csharp
public float Phase { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_Finish()'></a>
***
### GLTesselationShaderSinewave.Finish() Method
Finish shader  
```csharp
public override void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLTesselationShaderSinewave.Start(GLMatrixCalc) Method
Start, bind and program uniforms  
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
