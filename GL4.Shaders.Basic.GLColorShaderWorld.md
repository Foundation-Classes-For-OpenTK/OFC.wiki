##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Basic](GLOFC-Class-List#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLColorShaderWorld Class
Fixed position shader with vertex colours  
```csharp
public class GLColorShaderWorld : GLOFC.GL4.Shaders.GLShaderPipeline
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') &#129106; GLColorShaderWorld  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLColorShaderWorld_GLColorShaderWorld(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLColorShaderWorld.GLColorShaderWorld(Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Constructor   
           Requires:  
                location 0 vec4 positions of world positions  
                location 1 vec4 colours of each vertex  
                uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock  
           
```csharp
public GLColorShaderWorld(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> start=null, System.Action<GLOFC.GL4.IGLProgramShader> finish=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLColorShaderWorld_GLColorShaderWorld(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_start'></a>
`start` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLColorShaderWorld_GLColorShaderWorld(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_finish'></a>
`finish` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
