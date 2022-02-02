##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Stars](GLOFC-Class-List#GLOFC_GL4_Shaders_Stars 'GLOFC.GL4.Shaders.Stars')
***
### GLPLStarSurfaceFragmentShader Class
Star surface shader  
```csharp
public class GLPLStarSurfaceFragmentShader : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLStarSurfaceFragmentShader  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_GLPLStarSurfaceFragmentShader()'></a>
***
### GLPLStarSurfaceFragmentShader.GLPLStarSurfaceFragmentShader() Constructor
Constructor 
```csharp
public GLPLStarSurfaceFragmentShader();
```
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Blackdeepness'></a>
***
### GLPLStarSurfaceFragmentShader.Blackdeepness Property
How dark is each spot
```csharp
public float Blackdeepness { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Concentrationequator'></a>
***
### GLPLStarSurfaceFragmentShader.Concentrationequator Property
Spots, how spread out 
```csharp
public float Concentrationequator { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Frequency'></a>
***
### GLPLStarSurfaceFragmentShader.Frequency Property
Spots, higher, more but small
```csharp
public float Frequency { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Scutoff'></a>
***
### GLPLStarSurfaceFragmentShader.Scutoff Property
Spots, Bar to pass, lower more, higher lots 0.4 lots, 0.6 few
```csharp
public float Scutoff { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_TimeDeltaSpots'></a>
***
### GLPLStarSurfaceFragmentShader.TimeDeltaSpots Property
Time delta for spots, move to make it animate 
```csharp
public float TimeDeltaSpots { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_TimeDeltaSurface'></a>
***
### GLPLStarSurfaceFragmentShader.TimeDeltaSurface Property
Time delta for surface, move to make it animate 
```csharp
public float TimeDeltaSurface { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_UnRadius'></a>
***
### GLPLStarSurfaceFragmentShader.UnRadius Property
Spots, Lower, more diffused 
```csharp
public float UnRadius { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_UpdateControls'></a>
***
### GLPLStarSurfaceFragmentShader.UpdateControls Property
Set to make Freq/UnRadius/Scutoff/Blackdeepness/Concentrationequator be updated
```csharp
public bool UpdateControls { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLStarSurfaceFragmentShader.Start(GLMatrixCalc) Method
Start shader
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
