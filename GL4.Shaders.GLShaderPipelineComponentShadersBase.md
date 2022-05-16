##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders](Class-List#GLOFC.GL4.Shaders 'GLOFC.GL4.Shaders')
***
### GLShaderPipelineComponentShadersBase Class
Base class for all pipeline shaders parts. Derive from this to create a pipeline shader  
Once compiled and linked these are added to a GLShaderPipeline to form a complete shader  
```csharp
public abstract class GLShaderPipelineComponentShadersBase :
GLOFC.GL4.IGLPipelineComponentShader,
GLOFC.GL4.IGLShader,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShaderPipelineComponentShadersBase  

Derived  
&#8627; [GLPLFragmentIDShaderColor](GL4.Shaders.Fragment.GLPLFragmentIDShaderColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentIDShaderColor')  
&#8627; [GLPLFragmentShaderBindlessTexture](GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture')  
&#8627; [GLPLFragmentShaderFixedColor](GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor')  
&#8627; [GLPLFragmentShaderTexture](GL4.Shaders.Fragment.GLPLFragmentShaderTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture')  
&#8627; [GLPLFragmentShaderTexture2DBlend](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend')  
&#8627; [GLPLFragmentShaderTexture2DDiscard](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard')  
&#8627; [GLPLFragmentShaderTexture2DIndexed](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed')  
&#8627; [GLPLFragmentShaderTexture2DIndexMulti](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti')  
&#8627; [GLPLFragmentShaderTextureOffset](GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset')  
&#8627; [GLPLFragmentShaderTextureTriStrip](GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip')  
&#8627; [GLPLFragmentShaderTextureTriStripColorReplace](GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace')  
&#8627; [GLPLFragmentShaderUniformColor](GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor')  
&#8627; [GLPLFragmentShaderVSColor](GL4.Shaders.Fragment.GLPLFragmentShaderVSColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderVSColor')  
&#8627; [GLPLGeoShaderFindTriangles](GL4.Shaders.Geo.GLPLGeoShaderFindTriangles 'GLOFC.GL4.Shaders.Geo.GLPLGeoShaderFindTriangles')  
&#8627; [GLPLStarSurfaceFragmentShader](GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader 'GLOFC.GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader')  
&#8627; [GLPLTesselationControl](GL4.Shaders.Tesselation.GLPLTesselationControl 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationControl')  
&#8627; [GLPLTesselationEvaluateSinewave](GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave')  
&#8627; [GLPLVertexScaleLookat](GL4.Shaders.Vertex.GLPLVertexScaleLookat 'GLOFC.GL4.Shaders.Vertex.GLPLVertexScaleLookat')  
&#8627; [GLPLVertexShaderColorModelObjectTranslation](GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation')  
&#8627; [GLPLVertexShaderColorWorldCoord](GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord')  
&#8627; [GLPLVertexShaderMatrixQuadTexture](GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture')  
&#8627; [GLPLVertexShaderMatrixTriStripTexture](GL4.Shaders.Vertex.GLPLVertexShaderMatrixTriStripTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixTriStripTexture')  
&#8627; [GLPLVertexShaderModelCommonObjectColor](GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor')  
&#8627; [GLPLVertexShaderModelCoordWorldAutoscale](GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale')  
&#8627; [GLPLVertexShaderModelMatrix](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix')  
&#8627; [GLPLVertexShaderModelMatrixColor](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor')  
&#8627; [GLPLVertexShaderModelMatrixTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture')  
&#8627; [GLPLVertexShaderModelObjectTranslation](GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation')  
&#8627; [GLPLVertexShaderModelTextureTranslation](GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation')  
&#8627; [GLPLVertexShaderModelTranslationTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture')  
&#8627; [GLPLVertexShaderModelWorldTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture')  
&#8627; [GLPLVertexShaderModelWorldUniform](GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform')  
&#8627; [GLPLVertexShaderScreenTexture](GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture')  
&#8627; [GLPLVertexShaderViewSpace](GL4.Shaders.Vertex.GLPLVertexShaderViewSpace 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderViewSpace')  
&#8627; [GLPLVertexShaderWorldCoord](GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord')  
&#8627; [GLPLVertexShaderWorldPalletColor](GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor')  
&#8627; [GLPLVertexShaderWorldTexture](GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture')  
&#8627; [GLPLVertexShaderWorldTextureTriStrip](GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip')  
&#8627; [GLPLVertexShaderWorldTextureTriStripNorm](GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStripNorm 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStripNorm')  
&#8627; [GLPLGeometricShaderVolumetric](GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric')  
&#8627; [GLPLVertexShaderVolumetric](GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric')  

Implements [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Compiled'></a>
***
### GLShaderPipelineComponentShadersBase.Compiled Property
Is it successfully compiled
```csharp
public bool Compiled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Compiled](GL4.IGLPipelineComponentShader#GLOFC.GL4.IGLPipelineComponentShader.Compiled 'GLOFC.GL4.IGLPipelineComponentShader.Compiled')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Id'></a>
***
### GLShaderPipelineComponentShadersBase.Id Property
GL ID
```csharp
public int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLShader#GLOFC.GL4.IGLShader.Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Program'></a>
***
### GLShaderPipelineComponentShadersBase.Program Property
Program object 
```csharp
protected GLOFC.GL4.GLProgram Program { get; set; }
```
##### Property Value
[GLProgram](GL4.GLProgram 'GLOFC.GL4.GLProgram')
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_References'></a>
***
### GLShaderPipelineComponentShadersBase.References Property
Number of references for this component. If a pipeline component is shared between multiple pipeline shaders, this will be 2 or more
```csharp
public int References { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [References](GL4.IGLPipelineComponentShader#GLOFC.GL4.IGLPipelineComponentShader.References 'GLOFC.GL4.IGLPipelineComponentShader.References')  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)'></a>
***
### GLShaderPipelineComponentShadersBase.CompileLink(ShaderType, string, string, object[], string[], TransformFeedbackMode, bool, string) Method
Compile and link the pipeline component.  
If you specify varyings, you must set up a buffer, and a start action of Gl.BindBuffer(GL.TRANSFORM_FEEDBACK_BUFFER,bufid) AND BeingTransformFeedback.  
```csharp
protected bool CompileLink(OpenTK.Graphics.OpenGL4.ShaderType shadertype, string codelisting, out string compilerreport, object[] constvalues=null, string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool saveable=false, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
Shader type,Fragment, Vertex etc 
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_codelisting'></a>
`codelisting` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_compilerreport'></a>
`compilerreport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Compiler and linker report 
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_constvalues'></a>
`constvalues` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackVaryings.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, output the post processed code listing to this file
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled and linked, even if compiler reported text
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Dispose()'></a>
***
### GLShaderPipelineComponentShadersBase.Dispose() Method
Dispose of the pipeline subcomponent 
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Finish()'></a>
***
### GLShaderPipelineComponentShadersBase.Finish() Method
Finish action, override to intercept 
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderPipelineComponentShadersBase.GetBinary(BinaryFormat) Method
Get the binary of the shader. Must have linked with wantbinary 
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC.GL4.IGLPipelineComponentShader#GLOFC.GL4.IGLPipelineComponentShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat) 'GLOFC.GL4.IGLPipelineComponentShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderPipelineComponentShadersBase.Load(byte[], BinaryFormat) Method
Load the binary into the shader 
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLPipelineComponentShader#GLOFC_GL4_IGLPipelineComponentShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLPipelineComponentShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLShaderPipelineComponentShadersBase.Start(GLMatrixCalc) Method
Start action, override to intercept 
```csharp
public virtual void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
