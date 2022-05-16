##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders](Class-List#GLOFC.GL4.Shaders 'GLOFC.GL4.Shaders')
***
### GLShaderCompute Class
Compute Shader class. Inherit from this to make a compute shader   
You can either run it directly, or you can add it to a RenderableList to mix it with renderable items  
```csharp
public abstract class GLShaderCompute :
GLOFC.GL4.IGLProgramShader,
GLOFC.GL4.IGLShader,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShaderCompute  

Derived  
&#8627; [ComputeShaderGaussian](GL4.Shaders.Compute.ComputeShaderGaussian 'GLOFC.GL4.Shaders.Compute.ComputeShaderGaussian')  
&#8627; [ComputeShaderNoise3D](GL4.Shaders.Compute.ComputeShaderNoise3D 'GLOFC.GL4.Shaders.Compute.ComputeShaderNoise3D')  

Implements [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute()'></a>
***
### GLShaderCompute.GLShaderCompute() Constructor
Create a compute shader with default workgroup size
```csharp
public GLShaderCompute();
```
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(int_int_int_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)'></a>
***
### GLShaderCompute.GLShaderCompute(int, int, int, Action&lt;IGLProgramShader,GLMatrixCalc&gt;) Constructor
Create a compute shader with these workgroups and optional start action
```csharp
public GLShaderCompute(int x, int y, int z, System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(int_int_int_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_x'></a>
`x` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(int_int_int_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_y'></a>
`y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(int_int_int_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_z'></a>
`z` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(int_int_int_System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)'></a>
***
### GLShaderCompute.GLShaderCompute(Action&lt;IGLProgramShader,GLMatrixCalc&gt;) Constructor
Create a compute shader with default workgroup size and optional start action
```csharp
public GLShaderCompute(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GLShaderCompute(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Compiled'></a>
***
### GLShaderCompute.Compiled Property
Is it successfully compiled
```csharp
public bool Compiled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Compiled](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Compiled 'GLOFC.GL4.IGLProgramShader.Compiled')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Enable'></a>
***
### GLShaderCompute.Enable Property
If Enabled 
```csharp
public bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_FinishAction'></a>
***
### GLShaderCompute.FinishAction Property
Finish Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Id'></a>
***
### GLShaderCompute.Id Property
GL ID
```csharp
public int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLShader#GLOFC.GL4.IGLShader.Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Name'></a>
***
### GLShaderCompute.Name Property
Name of shader 
```csharp
public virtual string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Program'></a>
***
### GLShaderCompute.Program Property
Program object
```csharp
public GLOFC.GL4.GLProgram Program { get; set; }
```
##### Property Value
[GLProgram](GL4.GLProgram 'GLOFC.GL4.GLProgram')
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_RenderState'></a>
***
### GLShaderCompute.RenderState Property
Optional Render state. The shader can order a render state instead of each renderable item having one, if required 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.RenderState 'GLOFC.GL4.IGLProgramShader.RenderState')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_StartAction'></a>
***
### GLShaderCompute.StartAction Property
Start Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_XWorkgroupSize'></a>
***
### GLShaderCompute.XWorkgroupSize Property
Workgroup X size 
```csharp
public int XWorkgroupSize { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_YWorkgroupSize'></a>
***
### GLShaderCompute.YWorkgroupSize Property
Workgroup Y size
```csharp
public int YWorkgroupSize { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_ZWorkgroupSize'></a>
***
### GLShaderCompute.ZWorkgroupSize Property
Workgroup Z size
```csharp
public int ZWorkgroupSize { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)'></a>
***
### GLShaderCompute.CompileLink(string, string, object[], bool, string) Method
Compile the compute program  
```csharp
public bool CompileLink(string codelisting, out string compilerreport, object[] constvalues=null, bool saveable=false, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)_codelisting'></a>
`codelisting` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)_compilerreport'></a>
`compilerreport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Compiler and linker report 
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)_constvalues'></a>
`constvalues` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_CompileLink(string_string_object___bool_string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, output the post processed code listing to this file
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled and linked, even if compiler reported text
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Dispose()'></a>
***
### GLShaderCompute.Dispose() Method
Dispose of shader
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Finish()'></a>
***
### GLShaderCompute.Finish() Method
Finish shader. FinishAction is called 
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderCompute.GetBinary(BinaryFormat) Method
Get binary. Must have linked with wantbinary
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader_T_()'></a>
***
### GLShaderCompute.GetShader&lt;T&gt;() Method
Not implemented
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader_T_()_T'></a>
`T`  
  
##### Returns
[T](GL4.Shaders.GLShaderCompute#GLOFC.GL4.Shaders.GLShaderCompute.GetShader.T.().T 'GLOFC.GL4.Shaders.GLShaderCompute.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderCompute.GetShader&lt;T&gt;(ShaderType) Method
Not implemented
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.Shaders.GLShaderCompute#GLOFC.GL4.Shaders.GLShaderCompute.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.Shaders.GLShaderCompute.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderCompute.GetShader(ShaderType) Method
Get shader, always returns this
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType t);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderCompute.Load(byte[], BinaryFormat) Method
Load a binary compute shader
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Run()'></a>
***
### GLShaderCompute.Run() Method
Run the shader 
```csharp
public void Run();
```
  
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLShaderCompute.Start(GLMatrixCalc) Method
Start shader - execute compute. StartAction is called 
```csharp
public void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderCompute_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
