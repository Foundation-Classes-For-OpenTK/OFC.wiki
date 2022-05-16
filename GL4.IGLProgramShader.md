##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](Class-List#GLOFC.GL4 'GLOFC.GL4')
***
### IGLProgramShader Interface
Program Shader Interface 
```csharp
public interface IGLProgramShader :
GLOFC.GL4.IGLShader,
System.IDisposable
```

Derived  
&#8627; [GLOperationsBase](GL4.Operations.GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase')  
&#8627; [GLShaderCompute](GL4.Shaders.GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute')  
&#8627; [GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
&#8627; [GLShaderStandard](GL4.Shaders.GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard')  

Implements [IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_IGLProgramShader_Compiled'></a>
***
### IGLProgramShader.Compiled Property
Is it successfully compiled
```csharp
bool Compiled { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_IGLProgramShader_Enable'></a>
***
### IGLProgramShader.Enable Property
Shader enable
```csharp
bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_IGLProgramShader_FinishAction'></a>
***
### IGLProgramShader.FinishAction Property
Called when shader is removed.
```csharp
System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_IGLProgramShader_Name'></a>
***
### IGLProgramShader.Name Property
Name of shader
```csharp
string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_IGLProgramShader_RenderState'></a>
***
### IGLProgramShader.RenderState Property
Optional Render state. The shader can order a render state instead of each renderable item having one, if required 
```csharp
GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')
  
<a name='GLOFC_GL4_IGLProgramShader_StartAction'></a>
***
### IGLProgramShader.StartAction Property
Called when shader starts.
```csharp
System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
***
# Methods
<a name='GLOFC_GL4_IGLProgramShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### IGLProgramShader.GetBinary(BinaryFormat) Method
Return the binary version of the shader for storage.  Must have linked with wantbinary
```csharp
byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_IGLProgramShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_IGLProgramShader_GetShader_T_()'></a>
***
### IGLProgramShader.GetShader&lt;T&gt;() Method
Get a subcomponent of type T. Excepts if not present or no subcomponents
```csharp
T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_IGLProgramShader_GetShader_T_()_T'></a>
`T`  
  
##### Returns
[T](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.().T 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;().T')  
  
<a name='GLOFC_GL4_IGLProgramShader_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### IGLProgramShader.GetShader&lt;T&gt;(ShaderType) Method
Get a subcomponent of type T from shader type st. Excepts if not present or no subcomponents
```csharp
T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType st)
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_IGLProgramShader_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_IGLProgramShader_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_st'></a>
`st` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  
  
<a name='GLOFC_GL4_IGLProgramShader_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### IGLProgramShader.GetShader(ShaderType) Method
Return a component shader. If the shader does not have subcomponents, its will return itself.
```csharp
GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType st);
```
##### Parameters
<a name='GLOFC_GL4_IGLProgramShader_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_st'></a>
`st` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader')  
  
<a name='GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### IGLProgramShader.Load(byte[], BinaryFormat) Method
Load a binary image of a shader from storage
```csharp
void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
