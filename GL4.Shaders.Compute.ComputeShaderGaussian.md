##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Compute](GLOFC-Class-List#GLOFC_GL4_Shaders_Compute 'GLOFC.GL4.Shaders.Compute')
***
### ComputeShaderGaussian Class
Compute shader, 1D gaussian distribution, 8x8x8 multiple   
```csharp
public class ComputeShaderGaussian : GLOFC.GL4.Shaders.GLShaderCompute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderCompute](GLOFC_GL4_Shaders_GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute') &#129106; ComputeShaderGaussian  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)'></a>
***
### ComputeShaderGaussian.ComputeShaderGaussian(int, float, float, float, int, bool) Constructor
Constructor  
Requires:  
     1D texture to write to, bound on binding point  
```csharp
public ComputeShaderGaussian(int points, float centre, float width, float stddist, int binding=4, bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_points'></a>
`points` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of points, must be a multiple of 8 
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_centre'></a>
`centre` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Centre noise value (example 2) of guassian distribution
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width noise value (example 2)
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_stddist'></a>
`stddist` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Standard distribution (example 1.5)
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding of texture
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian_ComputeShaderGaussian(int_float_float_float_int_bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Is shader to be saveable
  
  
