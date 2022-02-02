##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderColorModelCoordWithObjectTranslation Class
Shader, Translation, Colour, Modelpos, transform  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords. W is ignored  
     location 1 : vec4 colour  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 array of transforms  
Out:  
     gl_Position  
     location 0 : vs_color  
     location 1 : modelpos  
```csharp
public class GLPLVertexShaderColorModelCoordWithObjectTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderColorModelCoordWithObjectTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLPLVertexShaderColorModelCoordWithObjectTranslation.GLPLVertexShaderColorModelCoordWithObjectTranslation(byte[], BinaryFormat) Constructor
Load from binary  
```csharp
public GLPLVertexShaderColorModelCoordWithObjectTranslation(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat bf);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bf'></a>
`bf` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.google.com/search?q=opengl+BinaryFormat 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)'></a>
***
### GLPLVertexShaderColorModelCoordWithObjectTranslation.GLPLVertexShaderColorModelCoordWithObjectTranslation(string[], TransformFeedbackMode, bool) Constructor
Constructor  
```csharp
public GLPLVertexShaderColorModelCoordWithObjectTranslation(string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool saveable=false);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.google.com/search?q=opengl+TransformFeedbackMode 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectTranslation_GLPLVertexShaderColorModelCoordWithObjectTranslation(string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
  
