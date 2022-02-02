##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Basic](index#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLFixedColorShaderWithObjectTranslation Class
Translation shader with vertex colours, fixed colour  
Requires:  
     location 0 vec4 positions of model  
     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock  
     uniform 22 matrix4 transform of model->world positions, supply using per object binding  
```csharp
public class GLFixedColorShaderWithObjectTranslation : GLOFC.GL4.Shaders.GLShaderPipeline
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') &#129106; GLFixedColorShaderWithObjectTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithObjectTranslation_GLFixedColorShaderWithObjectTranslation(System_Drawing_Color_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLFixedColorShaderWithObjectTranslation.GLFixedColorShaderWithObjectTranslation(Color, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Constructor. Give color 
```csharp
public GLFixedColorShaderWithObjectTranslation(System.Drawing.Color c, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> start=null, System.Action<GLOFC.GL4.IGLProgramShader> finish=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithObjectTranslation_GLFixedColorShaderWithObjectTranslation(System_Drawing_Color_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithObjectTranslation_GLFixedColorShaderWithObjectTranslation(System_Drawing_Color_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_start'></a>
`start` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithObjectTranslation_GLFixedColorShaderWithObjectTranslation(System_Drawing_Color_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_finish'></a>
`finish` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
