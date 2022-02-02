##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Basic](index#GLOFC_GL4_Shaders_Basic 'GLOFC.GL4.Shaders.Basic')
***
### GLTexturedShader2DBlendWithWorldCoord Class
Texture, translation, 2d blend  
Requires:  
     location 0 : position: vec4 vertex array of positions  
     location 1 : vec2 texture co-ords  
     tex binding 1 : textureObject : 2D array texture of two bitmaps, 0 and 1.  
     uniform block 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 transform  
     uniform 30 : uniform float blend between the two texture  
```csharp
public class GLTexturedShader2DBlendWithWorldCoord : GLOFC.GL4.Shaders.GLShaderPipeline
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') &#129106; GLTexturedShader2DBlendWithWorldCoord  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Basic_GLTexturedShader2DBlendWithWorldCoord_GLTexturedShader2DBlendWithWorldCoord(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLTexturedShader2DBlendWithWorldCoord.GLTexturedShader2DBlendWithWorldCoord(Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Constructor  
```csharp
public GLTexturedShader2DBlendWithWorldCoord(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> start=null, System.Action<GLOFC.GL4.IGLProgramShader> finish=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Basic_GLTexturedShader2DBlendWithWorldCoord_GLTexturedShader2DBlendWithWorldCoord(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_start'></a>
`start` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_Basic_GLTexturedShader2DBlendWithWorldCoord_GLTexturedShader2DBlendWithWorldCoord(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_finish'></a>
`finish` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
