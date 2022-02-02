##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationEndQuery Class
End a query operation  
```csharp
public class GLOperationEndQuery : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationEndQuery  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)'></a>
***
### GLOperationEndQuery.GLOperationEndQuery(GLOperationQuery, Action&lt;GLOperationEndQuery&gt;) Constructor
Constructor, set up End Query instance  
```csharp
public GLOperationEndQuery(GLOFC.GL4.Operations.GLOperationQuery query, System.Action<GLOFC.GL4.Operations.GLOperationEndQuery> querycomplete=null);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)_query'></a>
`query` [GLOperationQuery](GL4.Operations.GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')  
Give the query instance created by GLOperationQuery
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)_querycomplete'></a>
`querycomplete` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
Action on complete
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Query'></a>
***
### GLOperationEndQuery.Query Property
GLOperationQuery instance 
```csharp
public GLOFC.GL4.Operations.GLOperationQuery Query { get; set; }
```
##### Property Value
[GLOperationQuery](GL4.Operations.GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_QueryComplete'></a>
***
### GLOperationEndQuery.QueryComplete Property
Called on query complete. FinishAction is also called, but this provides the correct class for immediate use.
```csharp
public System.Action<GLOFC.GL4.Operations.GLOperationEndQuery> QueryComplete { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_BeginConditional(OpenTK_Graphics_OpenGL4_ConditionalRenderType)'></a>
***
### GLOperationEndQuery.BeginConditional(ConditionalRenderType) Method
Begin a conditional section conditioned on the result of this query   
           Use GLOperationEndConditionalRender to finish the condition section.
```csharp
public void BeginConditional(OpenTK.Graphics.OpenGL4.ConditionalRenderType mode);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_BeginConditional(OpenTK_Graphics_OpenGL4_ConditionalRenderType)_mode'></a>
`mode` [OpenTK.Graphics.OpenGL4.ConditionalRenderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginConditionalRender.xhtml 'OpenTK.Graphics.OpenGL4.ConditionalRenderType')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationEndQuery.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuery(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
***
### GLOperationEndQuery.GetQuery(GetQueryObjectParam) Method
Get the query data as an integer.  See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml</href>
```csharp
public int GetQuery(OpenTK.Graphics.OpenGL4.GetQueryObjectParam pname=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuery(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_pname'></a>
`pname` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
Query parameter, nominally QueryResult. Also GL_QUERY_RESULT_NO_WAIT or GL_QUERY_RESULT_AVAILABLE. (use OpenTK Names)
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Integer result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
***
### GLOperationEndQuery.GetQuerya(int, GetQueryObjectParam) Method
Get the query data as an int[]. See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml</href>
```csharp
public int[] GetQuerya(int length, OpenTK.Graphics.OpenGL4.GetQueryObjectParam pname=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Buffer length of query result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_pname'></a>
`pname` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
Query parameter, nominally QueryResult. Also GL_QUERY_RESULT_NO_WAIT or GL_QUERY_RESULT_AVAILABLE. (use OpenTK Names)
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
int[] result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
***
### GLOperationEndQuery.GetQueryal(int, GetQueryObjectParam) Method
Get the query data as an long[]. See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml</href>
```csharp
public long[] GetQueryal(int length, OpenTK.Graphics.OpenGL4.GetQueryObjectParam pname=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Buffer length of query result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_pname'></a>
`pname` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
Query parameter, nominally QueryResult. Also GL_QUERY_RESULT_NO_WAIT or GL_QUERY_RESULT_AVAILABLE. (use OpenTK Names)
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
long[] result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryl(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
***
### GLOperationEndQuery.GetQueryl(GetQueryObjectParam) Method
Get the query data as an long. See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml</href>
```csharp
public long GetQueryl(OpenTK.Graphics.OpenGL4.GetQueryObjectParam pname=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryl(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_pname'></a>
`pname` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
Query parameter, nominally QueryResult. Also GL_QUERY_RESULT_NO_WAIT or GL_QUERY_RESULT_AVAILABLE. (use OpenTK Names)
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
Long result
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_IsAvailable()'></a>
***
### GLOperationEndQuery.IsAvailable() Method
Is result available? 
```csharp
public bool IsAvailable();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)'></a>
***
### GLOperationEndQuery.UpdateBuffer(int, QueryObjectParameterName) Method
Update the buffer given in GLOperationQuery.   
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml</href>
```csharp
public void UpdateBuffer(int offset, OpenTK.Graphics.OpenGL4.QueryObjectParameterName pname=OpenTK.Graphics.OpenGL4.QueryObjectParameterName.QueryResult);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into buffer to write the data to
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)_pname'></a>
`pname` [OpenTK.Graphics.OpenGL4.QueryObjectParameterName](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryObject.xhtml 'OpenTK.Graphics.OpenGL4.QueryObjectParameterName')  
Query parameter, nominally QueryResult. Also GL_QUERY_RESULT_NO_WAIT or GL_QUERY_RESULT_AVAILABLE. (use OpenTK Names)
  
  
