##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationQueryTimeStamp Class
Query for returning timestamp from openGL  
```csharp
public class GLOperationQueryTimeStamp : GLOFC.GL4.Operations.GLOperationsBase,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationQueryTimeStamp  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_GLOperationQueryTimeStamp()'></a>
***
### GLOperationQueryTimeStamp.GLOperationQueryTimeStamp() Constructor
Constructor, create a time query
```csharp
public GLOperationQueryTimeStamp();
```
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_QueryComplete'></a>
***
### GLOperationQueryTimeStamp.QueryComplete Property
Called on query execution. FinishAction is also called, but this provides the correct class for immediate use 
```csharp
public System.Action<GLOFC.GL4.Operations.GLOperationQueryTimeStamp> QueryComplete { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLOperationQueryTimeStamp](GLOFC_GL4_Operations_GLOperationQueryTimeStamp 'GLOFC.GL4.Operations.GLOperationQueryTimeStamp')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_Dispose()'></a>
***
### GLOperationQueryTimeStamp.Dispose() Method
Dispose of the query timestamp 
```csharp
public override void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationQueryTimeStamp.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_GetCounter(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
***
### GLOperationQueryTimeStamp.GetCounter(GetQueryObjectParam) Method
Get the timestamp in nanoseconds 
```csharp
public long GetCounter(OpenTK.Graphics.OpenGL4.GetQueryObjectParam p=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_GetCounter(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_GL4_Operations_GLOperationQueryTimeStamp_IsAvailable()'></a>
***
### GLOperationQueryTimeStamp.IsAvailable() Method
Is the timestamp query ready? 
```csharp
public bool IsAvailable();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
