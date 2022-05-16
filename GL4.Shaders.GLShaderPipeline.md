##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders](Class-List#GLOFC.GL4.Shaders 'GLOFC.GL4.Shaders')
***
### GLShaderPipeline Class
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
&#8627; [GLColorShaderObjectTranslation](GL4.Shaders.Basic.GLColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLColorShaderObjectTranslation')  
&#8627; [GLColorShaderWorld](GL4.Shaders.Basic.GLColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLColorShaderWorld')  
&#8627; [GLFixedColorShaderObjectTranslation](GL4.Shaders.Basic.GLFixedColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderObjectTranslation')  
&#8627; [GLFixedColorShaderWorld](GL4.Shaders.Basic.GLFixedColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderWorld')  
&#8627; [GLTesselationShaderSinewaveAutoscale](GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscale 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscale')  
&#8627; [GLTexturedShader2DBlendWorld](GL4.Shaders.Basic.GLTexturedShader2DBlendWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShader2DBlendWorld')  
&#8627; [GLTexturedShaderObjectCommonTranslation](GL4.Shaders.Basic.GLTexturedShaderObjectCommonTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectCommonTranslation')  
&#8627; [GLTexturedShaderObjectTranslation](GL4.Shaders.Basic.GLTexturedShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectTranslation')  
&#8627; [GLTexturedShaderWorld](GL4.Shaders.Basic.GLTexturedShaderWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWorld')  
&#8627; [GLUniformColorShaderObjectTranslation](GL4.Shaders.Basic.GLUniformColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLUniformColorShaderObjectTranslation')  

Implements [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline()'></a>
***
### GLShaderPipeline.GLShaderPipeline() Constructor
Create a empty pipeline shader
```csharp
public GLShaderPipeline();
```
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderPipeline.GLShaderPipeline(byte[], BinaryFormat) Constructor
Create a pipeline shader from binary
```csharp
public GLShaderPipeline(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a optional vertex, tcs, tes, geo and fragment components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, GLOFC.GL4.IGLPipelineComponentShader tcs, GLOFC.GL4.IGLPipelineComponentShader tes, GLOFC.GL4.IGLPipelineComponentShader geo, GLOFC.GL4.IGLPipelineComponentShader fragment, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_tcs'></a>
`tcs` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_tes'></a>
`tes` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_geo'></a>
`geo` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fragment'></a>
`fragment` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a vertex and fragment components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, GLOFC.GL4.IGLPipelineComponentShader fragment, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fragment'></a>
`fragment` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLShaderPipeline.GLShaderPipeline(IGLPipelineComponentShader, Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a pipeline shader with a vertex components and with these optional start and finish actions
```csharp
public GLShaderPipeline(GLOFC.GL4.IGLPipelineComponentShader vertex, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(GLOFC_GL4_IGLPipelineComponentShader_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLShaderPipeline.GLShaderPipeline(Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Create a empty pipeline shader with these start and optional finish actions
```csharp
public GLShaderPipeline(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GLShaderPipeline(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Compiled'></a>
***
### GLShaderPipeline.Compiled Property
Is it successfully compiled
```csharp
public bool Compiled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Compiled](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Compiled 'GLOFC.GL4.IGLProgramShader.Compiled')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_ComponentFailed'></a>
***
### GLShaderPipeline.ComponentFailed Property
Have we tried to add a broken pipeline shader
```csharp
public bool ComponentFailed { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Enable'></a>
***
### GLShaderPipeline.Enable Property
If Enabled 
```csharp
public bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_FinishAction'></a>
***
### GLShaderPipeline.FinishAction Property
Finish Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Id'></a>
***
### GLShaderPipeline.Id Property
ID (not a GL ID)
```csharp
public int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLShader#GLOFC.GL4.IGLShader.Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Name'></a>
***
### GLShaderPipeline.Name Property
Name of shader. Standard name is type name and pipeline shaders, override to give a better name if required 
```csharp
public virtual string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_RenderState'></a>
***
### GLShaderPipeline.RenderState Property
Optional Render state. The shader can order a render state instead of each renderable item having one, if required 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.RenderState 'GLOFC.GL4.IGLProgramShader.RenderState')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_StartAction'></a>
***
### GLShaderPipeline.StartAction Property
Start Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderPipeline.Add(IGLPipelineComponentShader, ShaderType) Method
Add a pipeline shader of shadertype 
```csharp
public void Add(GLOFC.GL4.IGLPipelineComponentShader pipelineshader, OpenTK.Graphics.OpenGL4.ShaderType shadertype);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)_pipelineshader'></a>
`pipelineshader` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Add(GLOFC_GL4_IGLPipelineComponentShader_OpenTK_Graphics_OpenGL4_ShaderType)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertex(GLOFC_GL4_IGLPipelineComponentShader)'></a>
***
### GLShaderPipeline.AddVertex(IGLPipelineComponentShader) Method
Add vertex shader
```csharp
public void AddVertex(GLOFC.GL4.IGLPipelineComponentShader p);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertex(GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)'></a>
***
### GLShaderPipeline.AddVertexFragment(IGLPipelineComponentShader, IGLPipelineComponentShader) Method
Add vertex and fragment shaders
```csharp
public void AddVertexFragment(GLOFC.GL4.IGLPipelineComponentShader p, GLOFC.GL4.IGLPipelineComponentShader f);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_f'></a>
`f` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)'></a>
***
### GLShaderPipeline.AddVertexTCSTESGeoFragment(IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader, IGLPipelineComponentShader) Method
Add shaders: optional vertex, tcs, tes, geo and fragment shaders
```csharp
public void AddVertexTCSTESGeoFragment(GLOFC.GL4.IGLPipelineComponentShader p, GLOFC.GL4.IGLPipelineComponentShader tcs, GLOFC.GL4.IGLPipelineComponentShader tes, GLOFC.GL4.IGLPipelineComponentShader g, GLOFC.GL4.IGLPipelineComponentShader f);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_p'></a>
`p` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_tcs'></a>
`tcs` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_tes'></a>
`tes` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_g'></a>
`g` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_AddVertexTCSTESGeoFragment(GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_f'></a>
`f` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Dispose()'></a>
***
### GLShaderPipeline.Dispose() Method
Dispose of the shader
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Finish()'></a>
***
### GLShaderPipeline.Finish() Method
Finish the shader. Call Finish on each sumcomponent.  Then invoke FinishAction. Then unbind the program
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderPipeline.GetBinary(BinaryFormat) Method
Get the binary of the shader.  Must have linked with wantbinary
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_()'></a>
***
### GLShaderPipeline.GetShader&lt;T&gt;() Method
Get shader of type T.  Throws if not present
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_()_T'></a>
`T`  
  
##### Returns
[T](GL4.Shaders.GLShaderPipeline#GLOFC.GL4.Shaders.GLShaderPipeline.GetShader.T.().T 'GLOFC.GL4.Shaders.GLShaderPipeline.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderPipeline.GetShader&lt;T&gt;(ShaderType) Method
Get shader of type, cast to T. Throws if not correct type or shader not present. 
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.Shaders.GLShaderPipeline#GLOFC.GL4.Shaders.GLShaderPipeline.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.Shaders.GLShaderPipeline.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderPipeline.GetShader(ShaderType) Method
Get shader of type. Throws if shader not present. 
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType shadertype);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderPipeline.Load(byte[], BinaryFormat) Method
Load the binary into the shader
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLShaderPipeline.Start(GLMatrixCalc) Method
Start the shader. Bind the program and call Start on each sumcomponent.  Then invoke StartAction
```csharp
public virtual void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipeline_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
