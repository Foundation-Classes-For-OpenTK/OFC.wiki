##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Compute](GLOFC-Class-List#GLOFC_GL4_Shaders_Compute 'GLOFC.GL4.Shaders.Compute')
***
### ComputeShaderNoise3D Class
Compute shader, 3d noise, 8x8x8 multiple  
```csharp
public class ComputeShaderNoise3D : GLOFC.GL4.Shaders.GLShaderCompute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderCompute](GLOFC_GL4_Shaders_GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute') &#129106; ComputeShaderNoise3D  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)'></a>
***
### ComputeShaderNoise3D.ComputeShaderNoise3D(int, int, int, int, int, int, int, bool) Constructor
Constructor  
Requires:  
    3D texture to write to, bound on binding point  
```csharp
public ComputeShaderNoise3D(int width, int height, int depth, int wb, int hb, int db, int binding=3, bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of 3d texture, must be a multiple of 8 
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of 3d texture, must be a multiple of 8
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_depth'></a>
`depth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Depth of 3d texture, must be a multiple of 8
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_wb'></a>
`wb` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Noise width (controls granularity of noise across texture)
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_hb'></a>
`hb` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Noise height
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_db'></a>
`db` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Noise depth
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_binding'></a>
`binding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding of texture
  
<a name='GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D_ComputeShaderNoise3D(int_int_int_int_int_int_int_bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Is shader to be saveable
  
  
