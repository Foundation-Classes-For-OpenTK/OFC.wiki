#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.GL4.Shaders](GLOFC-Class-List#GLOFC_GL4_Shaders 'GLOFC.GL4.Shaders')
## GLShaderPipelineComponentShadersBase Class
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
&#8627; [GLPLFragmentIDShaderColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentIDShaderColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentIDShaderColor')  
&#8627; [GLPLFragmentShaderBindlessTexture](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture')  
&#8627; [GLPLFragmentShaderFixedColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderFixedColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor')  
&#8627; [GLPLFragmentShaderTexture](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture')  
&#8627; [GLPLFragmentShaderTexture2DBlend](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend')  
&#8627; [GLPLFragmentShaderTexture2DDiscard](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DDiscard 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard')  
&#8627; [GLPLFragmentShaderTexture2DIndexed](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed')  
&#8627; [GLPLFragmentShaderTexture2DIndexMulti](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexMulti 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti')  
&#8627; [GLPLFragmentShaderTextureOffset](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset')  
&#8627; [GLPLFragmentShaderTextureTriStrip](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip')  
&#8627; [GLPLFragmentShaderTextureTriStripColorReplace](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace')  
&#8627; [GLPLFragmentShaderUniformColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderUniformColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor')  
&#8627; [GLPLFragmentShaderVSColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderVSColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderVSColor')  
&#8627; [GLPLGeoShaderFindTriangles](GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles 'GLOFC.GL4.Shaders.Geo.GLPLGeoShaderFindTriangles')  
&#8627; [GLPLStarSurfaceFragmentShader](GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader 'GLOFC.GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader')  
&#8627; [GLPLTesselationControl](GLOFC_GL4_Shaders_Tesselation_GLPLTesselationControl 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationControl')  
&#8627; [GLPLTesselationEvaluateSinewave](GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave')  
&#8627; [GLPLVertexScaleLookat](GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat 'GLOFC.GL4.Shaders.Vertex.GLPLVertexScaleLookat')  
&#8627; [GLPLVertexShaderColorModelObjectTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation')  
&#8627; [GLPLVertexShaderColorWorldCoord](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord')  
&#8627; [GLPLVertexShaderMatrixQuadTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderMatrixQuadTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture')  
&#8627; [GLPLVertexShaderModelCommonObjectColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCommonObjectColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor')  
&#8627; [GLPLVertexShaderModelCoordWorldAutoscale](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWorldAutoscale 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale')  
&#8627; [GLPLVertexShaderModelMatrix](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrix 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix')  
&#8627; [GLPLVertexShaderModelMatrixColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrixColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor')  
&#8627; [GLPLVertexShaderModelMatrixTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrixTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture')  
&#8627; [GLPLVertexShaderModelObjectTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation')  
&#8627; [GLPLVertexShaderModelTextureTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTextureTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation')  
&#8627; [GLPLVertexShaderModelTranslationTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTranslationTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture')  
&#8627; [GLPLVertexShaderModelWorldTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture')  
&#8627; [GLPLVertexShaderModelWorldUniform](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldUniform 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform')  
&#8627; [GLPLVertexShaderScreenTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderScreenTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture')  
&#8627; [GLPLVertexShaderViewSpace](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderViewSpace 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderViewSpace')  
&#8627; [GLPLVertexShaderWorldCoord](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord')  
&#8627; [GLPLVertexShaderWorldPalletColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldPalletColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor')  
&#8627; [GLPLVertexShaderWorldTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture')  
&#8627; [GLPLVertexShaderWorldTextureTriStrip](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStrip 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip')  
&#8627; [GLPLVertexShaderWorldTextureTriStripNorm](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStripNorm')  
&#8627; [GLPLGeometricShaderVolumetric](GLOFC_GL4_Shaders_Volumetric_GLPLGeometricShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric')  
&#8627; [GLPLVertexShaderVolumetric](GLOFC_GL4_Shaders_Volumetric_GLPLVertexShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric')  

Implements [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Properties
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Id'></a>
## GLShaderPipelineComponentShadersBase.Id Property
GL ID
```csharp
public int Id { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Program'></a>
## GLShaderPipelineComponentShadersBase.Program Property
Program object 
```csharp
protected GLOFC.GL4.GLProgram Program { get; set; }
```
#### Property Value
[GLProgram](GLOFC_GL4_GLProgram 'GLOFC.GL4.GLProgram')
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_References'></a>
## GLShaderPipelineComponentShadersBase.References Property
Number of references for this component. If a pipeline component is shared between multiple pipeline shaders, this will be 2 or more
```csharp
public int References { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [References](GLOFC_GL4_IGLPipelineComponentShader#GLOFC_GL4_IGLPipelineComponentShader_References 'GLOFC.GL4.IGLPipelineComponentShader.References')  
  
### Methods
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)'></a>
## GLShaderPipelineComponentShadersBase.CompileLink(ShaderType, string, object[], string[], TransformFeedbackMode, bool, string, string) Method
Compile and link the pipeline component.  
If you specify varyings, you must set up a buffer, and a start action of Gl.BindBuffer(GL.TRANSFORM_FEEDBACK_BUFFER,bufid) AND BeingTransformFeedback.  
```csharp
protected void CompileLink(OpenTK.Graphics.OpenGL4.ShaderType shadertype, string codelisting, object[] constvalues=null, string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool saveable=false, string auxname="", string completeoutfile=null);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
Shader type,Fragment, Vertex etc 
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_codelisting'></a>
`codelisting` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_constvalues'></a>
`constvalues` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackVaryings.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_auxname'></a>
`auxname` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
For reporting purposes on error, name to give to shader 
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_CompileLink(OpenTK_Graphics_OpenGL4_ShaderType_string_object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string_string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, output the post processed code listing to this file
  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Dispose()'></a>
## GLShaderPipelineComponentShadersBase.Dispose() Method
Dispose of the pipeline subcomponent 
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Finish()'></a>
## GLShaderPipelineComponentShadersBase.Finish() Method
Finish action, override to intercept 
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLShaderPipelineComponentShadersBase.GetBinary(BinaryFormat) Method
Get the binary of the shader. Must have linked with wantbinary 
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
#### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC_GL4_IGLPipelineComponentShader#GLOFC_GL4_IGLPipelineComponentShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLPipelineComponentShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLShaderPipelineComponentShadersBase.Load(byte[], BinaryFormat) Method
Load the binary into the shader 
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLPipelineComponentShader#GLOFC_GL4_IGLPipelineComponentShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLPipelineComponentShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Start(GLOFC_GLMatrixCalc)'></a>
## GLShaderPipelineComponentShadersBase.Start(GLMatrixCalc) Method
Start action, override to intercept 
```csharp
public virtual void Start(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Start(GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
