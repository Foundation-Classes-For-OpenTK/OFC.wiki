##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Volumetric](GLOFC-Class-List#GLOFC_GL4_Shaders_Volumetric 'GLOFC.GL4.Shaders.Volumetric')
***
### GLPLGeometricShaderVolumetric Class
Geometric shader for volumetric shading  
Requires:  
    No vertex gl_position is fed in  
    Location 0: Instance count from vertex shader is used  
    uniform buffer: Volumetric info containing the point block and slice information - see shader  
```csharp
public class GLPLGeometricShaderVolumetric : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLGeometricShaderVolumetric  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Volumetric_GLPLGeometricShaderVolumetric_GLPLGeometricShaderVolumetric(int)'></a>
***
### GLPLGeometricShaderVolumetric.GLPLGeometricShaderVolumetric(int) Constructor
Constructor  
```csharp
public GLPLGeometricShaderVolumetric(int bufferbindingpoint);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Volumetric_GLPLGeometricShaderVolumetric_GLPLGeometricShaderVolumetric(int)_bufferbindingpoint'></a>
`bufferbindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Uniform buffer with volumetric info - see shader
  
  
