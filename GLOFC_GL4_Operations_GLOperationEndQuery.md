#### [GLOFC](index 'index')
### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationEndQuery Class
```csharp
public class GLOperationEndQuery : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationEndQuery  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)'></a>
## GLOperationEndQuery.GLOperationEndQuery(GLOperationQuery, Action&lt;GLOperationEndQuery&gt;) Constructor
```csharp
public GLOperationEndQuery(GLOFC.GL4.Operations.GLOperationQuery query, System.Action<GLOFC.GL4.Operations.GLOperationEndQuery> querycomplete=null);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)_query'></a>
`query` [GLOperationQuery](GLOFC_GL4_Operations_GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GLOperationEndQuery(GLOFC_GL4_Operations_GLOperationQuery_System_Action_GLOFC_GL4_Operations_GLOperationEndQuery_)_querycomplete'></a>
`querycomplete` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
### Properties
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Query'></a>
## GLOperationEndQuery.Query Property
```csharp
public GLOFC.GL4.Operations.GLOperationQuery Query { get; set; }
```
#### Property Value
[GLOperationQuery](GLOFC_GL4_Operations_GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_QueryComplete'></a>
## GLOperationEndQuery.QueryComplete Property
```csharp
public System.Action<GLOFC.GL4.Operations.GLOperationEndQuery> QueryComplete { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_BeginConditional(OpenTK_Graphics_OpenGL4_ConditionalRenderType)'></a>
## GLOperationEndQuery.BeginConditional(ConditionalRenderType) Method
```csharp
public void BeginConditional(OpenTK.Graphics.OpenGL4.ConditionalRenderType mode);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_BeginConditional(OpenTK_Graphics_OpenGL4_ConditionalRenderType)_mode'></a>
`mode` [OpenTK.Graphics.OpenGL4.ConditionalRenderType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.ConditionalRenderType 'OpenTK.Graphics.OpenGL4.ConditionalRenderType')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationEndQuery.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuery(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
## GLOperationEndQuery.GetQuery(GetQueryObjectParam) Method
```csharp
public int GetQuery(OpenTK.Graphics.OpenGL4.GetQueryObjectParam p=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuery(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.GetQueryObjectParam 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
## GLOperationEndQuery.GetQuerya(int, GetQueryObjectParam) Method
```csharp
public int[] GetQuerya(int length, OpenTK.Graphics.OpenGL4.GetQueryObjectParam p=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQuerya(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.GetQueryObjectParam 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
## GLOperationEndQuery.GetQueryal(int, GetQueryObjectParam) Method
```csharp
public long[] GetQueryal(int length, OpenTK.Graphics.OpenGL4.GetQueryObjectParam p=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryal(int_OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.GetQueryObjectParam 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryl(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)'></a>
## GLOperationEndQuery.GetQueryl(GetQueryObjectParam) Method
```csharp
public long GetQueryl(OpenTK.Graphics.OpenGL4.GetQueryObjectParam p=OpenTK.Graphics.OpenGL4.GetQueryObjectParam.QueryResult);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_GetQueryl(OpenTK_Graphics_OpenGL4_GetQueryObjectParam)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.GetQueryObjectParam](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.GetQueryObjectParam 'OpenTK.Graphics.OpenGL4.GetQueryObjectParam')  
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_IsAvailable()'></a>
## GLOperationEndQuery.IsAvailable() Method
```csharp
public bool IsAvailable();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)'></a>
## GLOperationEndQuery.UpdateBuffer(int, QueryObjectParameterName) Method
```csharp
public void UpdateBuffer(int offset, OpenTK.Graphics.OpenGL4.QueryObjectParameterName p=OpenTK.Graphics.OpenGL4.QueryObjectParameterName.QueryResult);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndQuery_UpdateBuffer(int_OpenTK_Graphics_OpenGL4_QueryObjectParameterName)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.QueryObjectParameterName](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.QueryObjectParameterName 'OpenTK.Graphics.OpenGL4.QueryObjectParameterName')  
  
  
