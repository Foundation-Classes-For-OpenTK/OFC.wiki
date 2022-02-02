##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationQuery Class
Query operation to begin a query  
```csharp
public class GLOperationQuery : GLOFC.GL4.Operations.GLOperationsBase,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationQuery  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationQuery_GLOperationQuery(OpenTK_Graphics_OpenGL4_QueryTarget_int_bool_GLOFC_GL4_GLBuffer)'></a>
***
### GLOperationQuery.GLOperationQuery(QueryTarget, int, bool, GLBuffer) Constructor
Constructor, set up the query.   
See <href>"https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginQueryIndexed.xhtml"</href>
```csharp
public GLOperationQuery(OpenTK.Graphics.OpenGL4.QueryTarget target, int index=0, bool createnow=false, GLOFC.GL4.GLBuffer querybuffer=null);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQuery_GLOperationQuery(OpenTK_Graphics_OpenGL4_QueryTarget_int_bool_GLOFC_GL4_GLBuffer)_target'></a>
`target` [OpenTK.Graphics.OpenGL4.QueryTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginQuery.xhtml 'OpenTK.Graphics.OpenGL4.QueryTarget')  
Target may be one of GL_SAMPLES_PASSED, GL_ANY_SAMPLES_PASSED, GL_ANY_SAMPLES_PASSED_CONSERVATIVE, GL_TIME_ELAPSED, GL_TIMESTAMP, GL_PRIMITIVES_GENERATED or GL_TRANSFORM_FEEDBACK_PRIMITIVES_WRITTEN. (use openTK IDs)
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GLOperationQuery(OpenTK_Graphics_OpenGL4_QueryTarget_int_bool_GLOFC_GL4_GLBuffer)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of query, normally 0
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GLOperationQuery(OpenTK_Graphics_OpenGL4_QueryTarget_int_bool_GLOFC_GL4_GLBuffer)_createnow'></a>
`createnow` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Create query now, or wait until Execute
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GLOperationQuery(OpenTK_Graphics_OpenGL4_QueryTarget_int_bool_GLOFC_GL4_GLBuffer)_querybuffer'></a>
`querybuffer` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
Optional, for GLOperationEndQuery, a buffer to store the query data into. Caller must allocate buffer
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationQuery_Index'></a>
***
### GLOperationQuery.Index Property
Query index
```csharp
public int Index { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_QueryBuffer'></a>
***
### GLOperationQuery.QueryBuffer Property
Buffer to hold query results. Allocated by caller
```csharp
public GLOFC.GL4.GLBuffer QueryBuffer { get; set; }
```
##### Property Value
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_Target'></a>
***
### GLOperationQuery.Target Property
Query target, see constructor 
```csharp
public OpenTK.Graphics.OpenGL4.QueryTarget Target { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.QueryTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginQuery.xhtml 'OpenTK.Graphics.OpenGL4.QueryTarget')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationQuery_Dispose()'></a>
***
### GLOperationQuery.Dispose() Method
Dispose of the query 
```csharp
public override void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationQuery.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQuery_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GetQueryName(OpenTK_Graphics_OpenGL4_QueryTarget_int_OpenTK_Graphics_OpenGL4_GetQueryParam)'></a>
***
### GLOperationQuery.GetQueryName(QueryTarget, int, GetQueryParam) Method
Get the query name. Only valid between begin and end..  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryIndexed.xhtml</href>
```csharp
public static int GetQueryName(OpenTK.Graphics.OpenGL4.QueryTarget target, int index, OpenTK.Graphics.OpenGL4.GetQueryParam param=OpenTK.Graphics.OpenGL4.GetQueryParam.CurrentQuery);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQuery_GetQueryName(OpenTK_Graphics_OpenGL4_QueryTarget_int_OpenTK_Graphics_OpenGL4_GetQueryParam)_target'></a>
`target` [OpenTK.Graphics.OpenGL4.QueryTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginQuery.xhtml 'OpenTK.Graphics.OpenGL4.QueryTarget')  
Target may be one of GL_SAMPLES_PASSED, GL_ANY_SAMPLES_PASSED, GL_ANY_SAMPLES_PASSED_CONSERVATIVE, GL_TIME_ELAPSED, GL_TIMESTAMP, GL_PRIMITIVES_GENERATED or GL_TRANSFORM_FEEDBACK_PRIMITIVES_WRITTEN. (use OpenTK names)
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GetQueryName(OpenTK_Graphics_OpenGL4_QueryTarget_int_OpenTK_Graphics_OpenGL4_GetQueryParam)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of query, normally 0
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_GetQueryName(OpenTK_Graphics_OpenGL4_QueryTarget_int_OpenTK_Graphics_OpenGL4_GetQueryParam)_param'></a>
`param` [OpenTK.Graphics.OpenGL4.GetQueryParam](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetQueryIndexed.xhtml 'OpenTK.Graphics.OpenGL4.GetQueryParam')  
Normall CurrentQuery. Specifies the symbolic name of a query object target parameter. Accepted values are GL_CURRENT_QUERY or GL_QUERY_COUNTER_BITS. (Use OpenTK names)
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Returns query data, nominally query name
  
<a name='GLOFC_GL4_Operations_GLOperationQuery_IsQuery(int)'></a>
***
### GLOperationQuery.IsQuery(int) Method
Is this ID a query? 
```csharp
public static bool IsQuery(int id);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationQuery_IsQuery(int)_id'></a>
`id` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
