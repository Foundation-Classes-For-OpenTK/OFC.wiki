##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](Class-List#GLOFC.GL4 'GLOFC.GL4')
***
### GLShaderLog Class
Shader log - use to control what happens if any shaders reports problems  
Accumulates shader reports, and allows control over assert  
Shader Source Log allows all shaders to write their shader text to a folder for analysis  
```csharp
public static class GLShaderLog
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShaderLog  
***
# Properties
<a name='GLOFC_GL4_GLShaderLog_AssertOnError'></a>
***
### GLShaderLog.AssertOnError Property
To assert on an compiler error or to continue, per context
```csharp
public static bool AssertOnError { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLShaderLog_Okay'></a>
***
### GLShaderLog.Okay Property
Has all compiling been okay, per context. Setting it once to false keeps it false
```csharp
public static bool Okay { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLShaderLog_ShaderLog'></a>
***
### GLShaderLog.ShaderLog Property
Shader log, per context
```csharp
public static string ShaderLog { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_GLShaderLog_ShaderSourceLog'></a>
***
### GLShaderLog.ShaderSourceLog Property
On set, set path to log area (do not need trailing slash). On get, returns log area or null 
```csharp
public static string ShaderSourceLog { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
***
# Methods
<a name='GLOFC_GL4_GLShaderLog_Add(string)'></a>
***
### GLShaderLog.Add(string) Method
Add to Shader log
```csharp
public static void Add(string s);
```
##### Parameters
<a name='GLOFC_GL4_GLShaderLog_Add(string)_s'></a>
`s` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_GLShaderLog_Outfile(string_string_string)'></a>
***
### GLShaderLog.Outfile(string, string, string) Method
Given a passedoutpath, and the shader source log setting, pass back a source output file name, or null  
```csharp
public static string Outfile(string passedoutpath, string rootname, string optname="");
```
##### Parameters
<a name='GLOFC_GL4_GLShaderLog_Outfile(string_string_string)_passedoutpath'></a>
`passedoutpath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
What the caller of the compile wanted, returned if no source log enabled
  
<a name='GLOFC_GL4_GLShaderLog_Outfile(string_string_string)_rootname'></a>
`rootname` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Root name of the shader to call file by
  
<a name='GLOFC_GL4_GLShaderLog_Outfile(string_string_string)_optname'></a>
`optname` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Optional name to add to the file name
  
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Log file, or null
  
<a name='GLOFC_GL4_GLShaderLog_Reset()'></a>
***
### GLShaderLog.Reset() Method
Reset Shader log
```csharp
public static void Reset();
```
  
