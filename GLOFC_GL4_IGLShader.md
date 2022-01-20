#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
## IGLShader Interface
Shader Interface. All shaders inherit from this 
```csharp
public interface IGLShader :
System.IDisposable
```

Derived  
&#8627; [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
&#8627; [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
&#8627; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase')  
&#8627; [GLShaderCompute](GLOFC_GL4_Shaders_GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute')  
&#8627; [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
&#8627; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase')  
&#8627; [GLShaderStandard](GLOFC_GL4_Shaders_GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Properties
<a name='GLOFC_GL4_IGLShader_Id'></a>
## IGLShader.Id Property
GL ID
```csharp
int Id { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Methods
<a name='GLOFC_GL4_IGLShader_Finish()'></a>
## IGLShader.Finish() Method
Called at shader removal, clean up
```csharp
void Finish();
```
  
<a name='GLOFC_GL4_IGLShader_Start(GLOFC_GLMatrixCalc)'></a>
## IGLShader.Start(GLMatrixCalc) Method
Called at shader start, do work at this point
```csharp
void Start(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_IGLShader_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
