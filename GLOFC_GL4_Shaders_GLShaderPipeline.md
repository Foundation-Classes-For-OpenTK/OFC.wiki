#### [GLOFC](index 'index')
### [GLOFC.GL4.Shaders](index#GLOFC_GL4_Shaders 'GLOFC.GL4.Shaders')
## GLShaderPipeline Class
Inherit from this to make a shader which uses a set of pipeline shaders (from ShaderPipelineShadersBase) to make up your whole shader  
A pipeline shader has a Start(), called by RenderableList when the shader is started. This calls all the Start() in each ShaderPipelineShaderBase  
StartAction, an optional hook to supply more start functionality  
A Finish() to clean up. This calls all the Finish() in each ShaderPipelineShaderBase  
FinishAction, an optional hook to supply more finish functionality  
```csharp
public class GLShaderPipeline :
GLOFC.GL4.IGLProgramShader,
GLOFC.GL4.IGLShader,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShaderPipeline  

Derived  
&#8627; [GLColorShaderWithObjectTranslation](GLOFC_GL4_Shaders_Basic_GLColorShaderWithObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLColorShaderWithObjectTranslation')  
&#8627; [GLColorShaderWithWorldCoord](GLOFC_GL4_Shaders_Basic_GLColorShaderWithWorldCoord 'GLOFC.GL4.Shaders.Basic.GLColorShaderWithWorldCoord')  
&#8627; [GLFixedColorShaderWithObjectTranslation](GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderWithObjectTranslation')  
&#8627; [GLFixedColorShaderWithWorldCoord](GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWithWorldCoord 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderWithWorldCoord')  
&#8627; [GLTesselationShaderSinewaveAutoscaleLookatInstanced](GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscaleLookatInstanced 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscaleLookatInstanced')  
&#8627; [GLTexturedShader2DBlendWithWorldCoord](GLOFC_GL4_Shaders_Basic_GLTexturedShader2DBlendWithWorldCoord 'GLOFC.GL4.Shaders.Basic.GLTexturedShader2DBlendWithWorldCoord')  
&#8627; [GLTexturedShaderWithObjectCommonTranslation](GLOFC_GL4_Shaders_Basic_GLTexturedShaderWithObjectCommonTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWithObjectCommonTranslation')  
&#8627; [GLTexturedShaderWithObjectTranslation](GLOFC_GL4_Shaders_Basic_GLTexturedShaderWithObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWithObjectTranslation')  
&#8627; [GLTexturedShaderWithWorldCoord](GLOFC_GL4_Shaders_Basic_GLTexturedShaderWithWorldCoord 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWithWorldCoord')  
&#8627; [GLUniformColorShaderWithObjectTranslation](GLOFC_GL4_Shaders_Basic_GLUniformColorShaderWithObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLUniformColorShaderWithObjectTranslation')  

Implements [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Constructors
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline()'></a>
## GLShaderPipeline.GLShaderPipeline() Constructor
Create a empty pipeline shader
```csharp
public GLShaderPipeline();
```
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLShaderPipeline.GLShaderPipeline(byte[], BinaryFormat) Constructor
Create a pipeline shader from binary
```csharp
public GLShaderPipeline(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.google.com/search?q=opengl+BinaryFormat 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
## GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a optional vertex, tcs, tes, geo and fragment components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, GLOFC.GL4.IGLPipelineComponentShader tcs, GLOFC.GL4.IGLPipelineComponentShader tes, GLOFC.GL4.IGLPipelineComponentShader geo, GLOFC.GL4.IGLPipelineComponentShader fragment, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_tcs'></a>
`tcs` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_tes'></a>
`tes` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_geo'></a>
`geo` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fragment'></a>
`fragment` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
## GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a vertex and fragment components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, GLOFC.GL4.IGLPipelineComponentShader fragment, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fragment'></a>
`fragment` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
## GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a vertex components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
## GLShaderPipeline.GLShaderPipeline(Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a empty pipeline shader with these start and optional finish actions
```csharp
public GLShaderPipeline(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
### Properties
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Enable'></a>
## GLShaderPipeline.Enable Property
If Enabled 
```csharp
public bool Enable { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_FinishAction'></a>
## GLShaderPipeline.FinishAction Property
Finish Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Id'></a>
## GLShaderPipeline.Id Property
ID (not a GL ID)
```csharp
public int Id { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Name'></a>
## GLShaderPipeline.Name Property
Name of shader. Standard name is type name and pipeline shaders, override to give a better name if required 
```csharp
public virtual string Name { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_StartAction'></a>
## GLShaderPipeline.StartAction Property
Start Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
### Methods
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)'></a>
## GLShaderPipeline.Add(IGLPipelineComponentShader, ShaderType) Method
Add a pipeline shader of shadertype 
```csharp
public void Add(GLOFC.GL4.IGLPipelineComponentShader pipelineshader, OpenTK.Graphics.OpenGL4.ShaderType shadertype);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)_pipelineshader'></a>
`pipelineshader` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.google.com/search?q=opengl+ShaderType 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertex(GLOFC_GL4_IGLPipelineComponentShader)'></a>
## GLShaderPipeline.AddVertex(IGLPipelineComponentShader) Method
Add vertex shader
```csharp
public void AddVertex(GLOFC.GL4.IGLPipelineComponentShader p);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertex(GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)'></a>
## GLShaderPipeline.AddVertexFragment(IGLPipelineComponentShader, IGLPipelineComponentShader) Method
Add vertex and fragment shaders
```csharp
public void AddVertexFragment(GLOFC.GL4.IGLPipelineComponentShader p, GLOFC.GL4.IGLPipelineComponentShader f);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_f'></a>
`f` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)'></a>
## GLShaderPipeline.AddVertexTCSTESGeoFragment(IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader) Method
Add shaders: optional vertex, tcs, tes, geo and fragment shaders
```csharp
public void AddVertexTCSTESGeoFragment(GLOFC.GL4.IGLPipelineComponentShader p, GLOFC.GL4.IGLPipelineComponentShader tcs, GLOFC.GL4.IGLPipelineComponentShader tes, GLOFC.GL4.IGLPipelineComponentShader g, GLOFC.GL4.IGLPipelineComponentShader f);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_tcs'></a>
`tcs` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_tes'></a>
`tes` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_g'></a>
`g` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_f'></a>
`f` [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Dispose()'></a>
## GLShaderPipeline.Dispose() Method
Dispose of the shader
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Finish()'></a>
## GLShaderPipeline.Finish() Method
Finish the shader. Call Finish on each sumcomponent.  Then invoke FinishAction. Then unbind the program
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLShaderPipeline.GetBinary(BinaryFormat) Method
Get the binary of the shader.  Must have linked with wantbinary
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.google.com/search?q=opengl+BinaryFormat 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
#### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_()'></a>
## GLShaderPipeline.GetShader&lt;T&gt;() Method
Get shader of type T.  Throws if not present
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
#### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_()_T'></a>
`T`  
  
#### Returns
[T](GLOFC_GL4_Shaders_GLShaderPipeline#GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_()_T 'GLOFC.GL4.Shaders.GLShaderPipeline.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader_T_() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
## GLShaderPipeline.GetShader&lt;T&gt;(ShaderType) Method
Get shader of type, cast to T. Throws if not correct type or shader not present. 
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
#### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.google.com/search?q=opengl+ShaderType 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
#### Returns
[T](GLOFC_GL4_Shaders_GLShaderPipeline#GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T 'GLOFC.GL4.Shaders.GLShaderPipeline.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
## GLShaderPipeline.GetShader(ShaderType) Method
Get shader of type. Throws if shader not present. 
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType shadertype);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.google.com/search?q=opengl+ShaderType 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
#### Returns
[IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader(OpenTK_Graphics_OpenGL4_ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLShaderPipeline.Load(byte[], BinaryFormat) Method
Load the binary into the shader
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.google.com/search?q=opengl+BinaryFormat 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Start(GLOFC_GLMatrixCalc)'></a>
## GLShaderPipeline.Start(GLMatrixCalc) Method
Start the shader. Bind the program and call Start on each sumcomponent.  Then invoke StartAction
```csharp
public virtual void Start(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Start(GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
