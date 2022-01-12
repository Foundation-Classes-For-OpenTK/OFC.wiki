#### [GLOFC](index 'index')
### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationFenceSync Class
```csharp
public class GLOperationFenceSync : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationFenceSync  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)'></a>
## GLOperationFenceSync.GLOperationFenceSync(SyncCondition, WaitSyncFlags) Constructor
```csharp
public GLOperationFenceSync(OpenTK.Graphics.OpenGL4.SyncCondition c=OpenTK.Graphics.OpenGL4.SyncCondition.SyncGpuCommandsComplete, OpenTK.Graphics.OpenGL4.WaitSyncFlags f=OpenTK.Graphics.OpenGL4.WaitSyncFlags.None);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_c'></a>
`c` [OpenTK.Graphics.OpenGL4.SyncCondition](https://www.google.com/search?q=opengl+SyncCondition 'OpenTK.Graphics.OpenGL4.SyncCondition')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_f'></a>
`f` [OpenTK.Graphics.OpenGL4.WaitSyncFlags](https://www.google.com/search?q=opengl+WaitSyncFlags 'OpenTK.Graphics.OpenGL4.WaitSyncFlags')  
  
  
### Properties
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Condition'></a>
## GLOperationFenceSync.Condition Property
```csharp
public OpenTK.Graphics.OpenGL4.SyncCondition Condition { get; set; }
```
#### Property Value
[OpenTK.Graphics.OpenGL4.SyncCondition](https://www.google.com/search?q=opengl+SyncCondition 'OpenTK.Graphics.OpenGL4.SyncCondition')
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Flags'></a>
## GLOperationFenceSync.Flags Property
```csharp
public OpenTK.Graphics.OpenGL4.WaitSyncFlags Flags { get; set; }
```
#### Property Value
[OpenTK.Graphics.OpenGL4.WaitSyncFlags](https://www.google.com/search?q=opengl+WaitSyncFlags 'OpenTK.Graphics.OpenGL4.WaitSyncFlags')
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Sync'></a>
## GLOperationFenceSync.Sync Property
```csharp
public GLOFC.GL4.GLFenceSync Sync { get; set; }
```
#### Property Value
[GLFenceSync](GLOFC_GL4_GLFenceSync 'GLOFC.GL4.GLFenceSync')
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)'></a>
## GLOperationFenceSync.ClientWait(ClientWaitSyncFlags, int) Method
```csharp
public OpenTK.Graphics.OpenGL4.WaitSyncStatus ClientWait(OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags flags, int timeout);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_flags'></a>
`flags` [OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags](https://www.google.com/search?q=opengl+ClientWaitSyncFlags 'OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[OpenTK.Graphics.OpenGL4.WaitSyncStatus](https://www.google.com/search?q=opengl+WaitSyncStatus 'OpenTK.Graphics.OpenGL4.WaitSyncStatus')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Dispose()'></a>
## GLOperationFenceSync.Dispose() Method
```csharp
public override void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationFenceSync.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)'></a>
## GLOperationFenceSync.Get(SyncParameterName) Method
```csharp
public int[] Get(OpenTK.Graphics.OpenGL4.SyncParameterName p=OpenTK.Graphics.OpenGL4.SyncParameterName.SyncStatus);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)_p'></a>
`p` [OpenTK.Graphics.OpenGL4.SyncParameterName](https://www.google.com/search?q=opengl+SyncParameterName 'OpenTK.Graphics.OpenGL4.SyncParameterName')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLWait(int)'></a>
## GLOperationFenceSync.GLWait(int) Method
```csharp
public void GLWait(int timeout);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLWait(int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
