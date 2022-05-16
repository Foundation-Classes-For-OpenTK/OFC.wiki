##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](Class-List#GLOFC.GL4 'GLOFC.GL4')
***
### GLProgram Class
This is the base for all programs  
             programs hold GLShaders which are compiled and linked into the Program  
             Once linked, the program can execute the shaders  
             it holds one or more GLShaders (Vertex/ Geo/ Fragment etc) 
```csharp
public class GLProgram :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLProgram  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLProgram_GLProgram()'></a>
***
### GLProgram.GLProgram() Constructor
Create a program
```csharp
public GLProgram();
```
  
<a name='GLOFC_GL4_GLProgram_GLProgram(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLProgram.GLProgram(byte[], BinaryFormat) Constructor
Create a program from a binary object
```csharp
public GLProgram(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_GLProgram(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLProgram_GLProgram(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLProgram_Created'></a>
***
### GLProgram.Created Property
Has it been created?
```csharp
public bool Created { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLProgram_Id'></a>
***
### GLProgram.Id Property
GL ID
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLProgram_Add(GLOFC_GL4_GLShader)'></a>
***
### GLProgram.Add(GLShader) Method
Add to program a shader 
```csharp
public void Add(GLOFC.GL4.GLShader s);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_Add(GLOFC_GL4_GLShader)_s'></a>
`s` [GLShader](GL4.GLShader 'GLOFC.GL4.GLShader')  
  
  
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)'></a>
***
### GLProgram.Compile(ShaderType, string, string, object[], string) Method
Compile the program  
```csharp
public bool Compile(OpenTK.Graphics.OpenGL4.ShaderType shadertype, string codelisting, out string compilerreport, object[] constvalues=null, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)_shadertype'></a>
`shadertype` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
Shader type,Fragment, Vertex etc 
  
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)_codelisting'></a>
`codelisting` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code
  
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)_compilerreport'></a>
`compilerreport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Compiler report, empty if no compiler info
  
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)_constvalues'></a>
`constvalues` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of constant values to use. Set of {name,value} pairs
  
<a name='GLOFC_GL4_GLProgram_Compile(OpenTK_Graphics_OpenGL4_ShaderType_string_string_object___string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If non null, output the post processed code listing to this file
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled
  
<a name='GLOFC_GL4_GLProgram_Dispose()'></a>
***
### GLProgram.Dispose() Method
Dispose of the program object 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLProgram_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLProgram.GetBinary(BinaryFormat) Method
Get binary. Must have linked with wantbinary 
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)'></a>
***
### GLProgram.Link(string, bool, string[], TransformFeedbackMode, bool) Method
Link the program.  
If you specify varyings, you must set up a buffer, and a start action of Gl.BindBuffer(GL.TRANSFORM_FEEDBACK_BUFFER,bufid) AND BeingTransformFeedback.  
```csharp
public bool Link(out string linkerreport, bool separable=false, string[] varyings=null, OpenTK.Graphics.OpenGL4.TransformFeedbackMode varymode=OpenTK.Graphics.OpenGL4.TransformFeedbackMode.InterleavedAttribs, bool wantbinary=false);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_linkerreport'></a>
`linkerreport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Linker report, empty if no linker info
  
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_separable'></a>
`separable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Set to true to allow for pipeline shaders
  
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_varyings'></a>
`varyings` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
List of varyings to report. See <href>https://www.khronos.org/opengl/wiki/Transform_Feedback</href> for details on how you can send varying to various binding indexes
  
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_varymode'></a>
`varymode` [OpenTK.Graphics.OpenGL4.TransformFeedbackMode](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackVaryings.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackMode')  
How to write the varying to the buffer
  
<a name='GLOFC_GL4_GLProgram_Link(string_bool_string___OpenTK_Graphics_OpenGL4_TransformFeedbackMode_bool)_wantbinary'></a>
`wantbinary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Set to true to allow GetBinary to work
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader linked
  
<a name='GLOFC_GL4_GLProgram_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLProgram.Load(byte[], BinaryFormat) Method
Load from binary, in binformat format 
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_GLProgram_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLProgram_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
  
<a name='GLOFC_GL4_GLProgram_Use()'></a>
***
### GLProgram.Use() Method
Use this program 
```csharp
public void Use();
```
  
