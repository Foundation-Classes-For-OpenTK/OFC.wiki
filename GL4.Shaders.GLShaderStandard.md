##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders](Class-List#GLOFC.GL4.Shaders 'GLOFC.GL4.Shaders')
***
### GLShaderStandard Class
Inherit from this if you have a shader which items makes its own set of vertext/fragment shaders all in one go, non pipelined  
A program shader has a Start(), called by RenderableList when the shader is started  
StartAction, an optional hook to supply more start functionality  
A Finish() to clean up  
FinishAction, an optional hook to supply more finish functionality  
You can use the CompileAndLink() function to quickly compile and link multiple shaders  
```csharp
public abstract class GLShaderStandard :
GLOFC.GL4.IGLProgramShader,
GLOFC.GL4.IGLShader,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShaderStandard  

Derived  
&#8627; [GLMultipleTexturedBlended](GL4.Shaders.Basic.GLMultipleTexturedBlended 'GLOFC.GL4.Shaders.Basic.GLMultipleTexturedBlended')  
&#8627; [GLTesselationShaderSinewave](GL4.Shaders.Basic.GLTesselationShaderSinewave 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewave')  
&#8627; [GLPointSpriteShader](GL4.Shaders.Sprites.GLPointSpriteShader 'GLOFC.GL4.Shaders.Sprites.GLPointSpriteShader')  
&#8627; [GLShaderStarCorona](GL4.Shaders.Stars.GLShaderStarCorona 'GLOFC.GL4.Shaders.Stars.GLShaderStarCorona')  

Implements [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GLShaderStandard()'></a>
***
### GLShaderStandard.GLShaderStandard() Constructor
Default Constructor 
```csharp
public GLShaderStandard();
```
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GLShaderStandard(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)'></a>
***
### GLShaderStandard.GLShaderStandard(Action&lt;IGLProgramShader,GLMatrixCalc&gt;, Action&lt;IGLProgramShader&gt;) Constructor
Constructor setting up start action and optionally finish action
```csharp
public GLShaderStandard(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa, System.Action<GLOFC.GL4.IGLProgramShader> fa=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GLShaderStandard(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GLShaderStandard(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc__System_Action_GLOFC_GL4_IGLProgramShader_)_fa'></a>
`fa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Compiled'></a>
***
### GLShaderStandard.Compiled Property
Is it successfully compiled
```csharp
public bool Compiled { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Compiled](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Compiled 'GLOFC.GL4.IGLProgramShader.Compiled')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Enable'></a>
***
### GLShaderStandard.Enable Property
If Enabled
```csharp
public bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_FinishAction'></a>
***
### GLShaderStandard.FinishAction Property
Finish Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Id'></a>
***
### GLShaderStandard.Id Property
GL ID
```csharp
public int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLShader#GLOFC.GL4.IGLShader.Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Name'></a>
***
### GLShaderStandard.Name Property
Name of shader. Standard name is type name, override to give a better name if required 
```csharp
public virtual string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Program'></a>
***
### GLShaderStandard.Program Property
Program object
```csharp
public GLOFC.GL4.GLProgram Program { get; set; }
```
##### Property Value
[GLProgram](GL4.GLProgram 'GLOFC.GL4.GLProgram')
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_RenderState'></a>
***
### GLShaderStandard.RenderState Property
Optional Render state. The shader can order a render state instead of each renderable item having one, if required 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.RenderState 'GLOFC.GL4.IGLProgramShader.RenderState')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_StartAction'></a>
***
### GLShaderStandard.StartAction Property
Start Action callback 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)'></a>
***
### GLShaderStandard.CompileLink(string, string, string, string, string, object[], object[], object[], object[], object[], string[], TransformFeedbackMode, bool, string) Method
Compile and link the pipeline component.   
If you specify varyings, you must set up a buffer, and a start action of Gl.BindBuffer(GL.TRANSFORM_FEEDBACK_BUFFER,bufid) AND BeingTransformFeedback.  
```csharp
public bool CompileLink(string vertex=null, string tcs=null, string tes=null, string geo=null, string frag=null, object[] vertexconstvars=null, object[] tcsconstvars=null, object[] tesconstvars=null, object[] geoconstvars=null, object[] fragconstvars=null, string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool saveable=false, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_vertex'></a>
`vertex` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tcs'></a>
`tcs` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tes'></a>
`tes` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_geo'></a>
`geo` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_frag'></a>
`frag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_vertexconstvars'></a>
`vertexconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tcsconstvars'></a>
`tcsconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tesconstvars'></a>
`tesconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_geoconstvars'></a>
`geoconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_fragconstvars'></a>
`fragconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackVaryings.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, save compiler source to this root namd and extension
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled and linked, even if compiler reported text
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)'></a>
***
### GLShaderStandard.CompileLink(string, string, string, string, string, string, object[], object[], object[], object[], object[], string[], TransformFeedbackMode, bool, string) Method
Compile and link the pipeline component.   
If you specify varyings, you must set up a buffer, and a start action of Gl.BindBuffer(GL.TRANSFORM_FEEDBACK_BUFFER,bufid) AND BeingTransformFeedback.  
```csharp
public bool CompileLink(out string compilerreport, string vertex=null, string tcs=null, string tes=null, string geo=null, string frag=null, object[] vertexconstvars=null, object[] tcsconstvars=null, object[] tesconstvars=null, object[] geoconstvars=null, object[] fragconstvars=null, string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool saveable=false, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_compilerreport'></a>
`compilerreport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Compiler and linker report 
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_vertex'></a>
`vertex` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tcs'></a>
`tcs` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tes'></a>
`tes` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_geo'></a>
`geo` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_frag'></a>
`frag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code for this shader type, or null
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_vertexconstvars'></a>
`vertexconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tcsconstvars'></a>
`tcsconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_tesconstvars'></a>
`tesconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_geoconstvars'></a>
`geoconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_fragconstvars'></a>
`fragconstvars` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackVaryings.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_saveable'></a>
`saveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if want to save to binary
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_CompileLink(string_string_string_string_string_string_object___object___object___object___object___string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool_string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, save compiler source to this root namd and extension
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled and linked, even if compiler reported text
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Dispose()'></a>
***
### GLShaderStandard.Dispose() Method
Dispose of the shader
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Finish()'></a>
***
### GLShaderStandard.Finish() Method
Finish the shader. Invoke FinishAction.
```csharp
public virtual void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderStandard.GetBinary(BinaryFormat) Method
Get the binary of the shader.  Must have linked with wantbinary
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader_T_()'></a>
***
### GLShaderStandard.GetShader&lt;T&gt;() Method
Not implemented
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader_T_()_T'></a>
`T`  
  
##### Returns
[T](GL4.Shaders.GLShaderStandard#GLOFC.GL4.Shaders.GLShaderStandard.GetShader.T.().T 'GLOFC.GL4.Shaders.GLShaderStandard.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderStandard.GetShader&lt;T&gt;(ShaderType) Method
Not implemented
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.Shaders.GLShaderStandard#GLOFC.GL4.Shaders.GLShaderStandard.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.Shaders.GLShaderStandard.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShaderStandard.GetShader(ShaderType) Method
Get shader. Type is irrelevant. 
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType t);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLShaderStandard.Load(byte[], BinaryFormat) Method
Load the binary into the shader
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLShaderStandard.Start(GLMatrixCalc) Method
Start the shader. Bind the program and then invoke StartAction
```csharp
public virtual void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_GLShaderStandard_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
