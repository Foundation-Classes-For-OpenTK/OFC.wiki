##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Basic](index#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLTesselationShaderSinewaveAutoscaleLookatInstanced Class
Shader, with tesselation, and Y change in amp using sin, autoscale   
```csharp
public class GLTesselationShaderSinewaveAutoscaleLookatInstanced : GLOFC.GL4.Shaders.GLShaderPipeline
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') &#129106; GLTesselationShaderSinewaveAutoscaleLookatInstanced  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)'></a>
***
### GLTesselationShaderSinewaveAutoscaleLookatInstanced.GLTesselationShaderSinewaveAutoscaleLookatInstanced(float, float, float, bool, bool, int, float, float, float) Constructor
Constructor  
```csharp
public GLTesselationShaderSinewaveAutoscaleLookatInstanced(float tesselation, float amplitude, float repeats, bool rotate=false, bool rotateelevation=true, int commontransformuniform=0, float autoscale=0f, float autoscalemin=0.1f, float autoscalemax=3f);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_tesselation'></a>
`tesselation` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Tesselation amount
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_amplitude'></a>
`amplitude` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Amplitude of sinewave
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_repeats'></a>
`repeats` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Repeats across object
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_rotate'></a>
`rotate` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
To rotate to viewer in azimuth
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
to rotate to viewer in elevation
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_commontransformuniform'></a>
`commontransformuniform` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Common transform uniform. 0 means off
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_autoscalemin'></a>
`autoscalemin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Minimum to scale to
  
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_GLTesselationShaderSinewaveAutoscaleLookatInstanced(float_float_float_bool_bool_int_float_float_float)_autoscalemax'></a>
`autoscalemax` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum to scale to
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced_Phase'></a>
***
### GLTesselationShaderSinewaveAutoscaleLookatInstanced.Phase Property
Phase of sinewave  
```csharp
public float Phase { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
