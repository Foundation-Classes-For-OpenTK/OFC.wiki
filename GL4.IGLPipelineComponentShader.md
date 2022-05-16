##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](Class-List#GLOFC.GL4 'GLOFC.GL4')
***
### IGLPipelineComponentShader Interface
Pipeline Component Shader Interface. All pipeline components must come from this  
```csharp
public interface IGLPipelineComponentShader :
GLOFC.GL4.IGLShader,
System.IDisposable
```

Derived  
&#8627; [GLShaderPipelineComponentShadersBase](GL4.Shaders.GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase')  

Implements [IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_IGLPipelineComponentShader_Compiled'></a>
***
### IGLPipelineComponentShader.Compiled Property
Is it successfully compiled
```csharp
bool Compiled { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_IGLPipelineComponentShader_References'></a>
***
### IGLPipelineComponentShader.References Property
Number of references across shaders to this component
```csharp
int References { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_IGLPipelineComponentShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### IGLPipelineComponentShader.GetBinary(BinaryFormat) Method
Return the binary version of the shader for storage.  Must have linked with wantbinary
```csharp
byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_IGLPipelineComponentShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_IGLPipelineComponentShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### IGLPipelineComponentShader.Load(byte[], BinaryFormat) Method
Load a binary image of a shader from storage
```csharp
void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_IGLPipelineComponentShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_IGLPipelineComponentShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
