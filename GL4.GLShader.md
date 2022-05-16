##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](Class-List#GLOFC.GL4 'GLOFC.GL4')
***
### GLShader Class
This is a GL shader object of type ShaderType.  
```csharp
public class GLShader :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShader  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLShader_GLShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLShader.GLShader(ShaderType) Constructor
Create a new stader of this shader type 
```csharp
public GLShader(OpenTK.Graphics.OpenGL4.ShaderType t);
```
##### Parameters
<a name='GLOFC_GL4_GLShader_GLShader(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLShader_Compiled'></a>
***
### GLShader.Compiled Property
Has it been compiled
```csharp
public bool Compiled { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLShader_Id'></a>
***
### GLShader.Id Property
GL ID
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLShader_IncludeModules'></a>
***
### GLShader.IncludeModules Property
Static set of Include Modules references (Namespace.Module) to search for files
```csharp
public static System.Collections.Generic.List<string> IncludeModules { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_GLShader_IncludePaths'></a>
***
### GLShader.IncludePaths Property
Static set of Include Paths to search for files
```csharp
public static System.Collections.Generic.List<string> IncludePaths { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
***
# Methods
<a name='GLOFC_GL4_GLShader_Compile(string_string_object___string)'></a>
***
### GLShader.Compile(string, string, object[], string) Method
Compile a shader with optional constvalues, report back the compiler report, an optional outfile of the text compiled, and true/false if the compile worked.  
```csharp
public bool Compile(string codelisting, out string compilereport, object[] constvalues=null, string completeoutfile=null);
```
##### Parameters
<a name='GLOFC_GL4_GLShader_Compile(string_string_object___string)_codelisting'></a>
`codelisting` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The codelisting is glsl with the following extensions:  
             #include resourcename  
             Resourcename can either be a reference to an OFC glsl file, from the GL4 root, such as Shaders.Volumetric.volumetricgeoshader.glsl  
             or it can be a fully qualified resource reference: TestOpenTk.Volumetrics.volumetricgeo3.glsl  
             or it can be a partial resource reference from a include modules path (no . at the end, fully qualified : TestOpenTk.Volumetrics)  
             or it can be a fully qualified filename (no quotes)  
             or a partial path from one of the static includepaths  
             Constant values (see constvalues) in the form:  
             const type Name = value  
             
  
<a name='GLOFC_GL4_GLShader_Compile(string_string_object___string)_compilereport'></a>
`compilereport` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Compiler report, empty if no compiler info
  
<a name='GLOFC_GL4_GLShader_Compile(string_string_object___string)_constvalues'></a>
`constvalues` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
constvalues allow you to override definitions in the script for const type var = value  
declare your variables in glsl like this (const int iterations = 10 for example)  
then include in call a list of (string,value) pairs to set the const values to (new object[] {"iterations",20})  
glsl types: int, float (passed in as float or double), System.Drawing.Color, bool,  
vec2 (OpenTK.Vector2), vec3 (OpenTK.Vector3), vec4 (as OpenTK.Vector4)  
vec4[] (OpenTK.Vector4[]), Color[]  )
  
<a name='GLOFC_GL4_GLShader_Compile(string_string_object___string)_completeoutfile'></a>
`completeoutfile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If you want the compiled code to be outputted
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if shader compiled, even if compiler reported text
  
<a name='GLOFC_GL4_GLShader_Dispose()'></a>
***
### GLShader.Dispose() Method
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
