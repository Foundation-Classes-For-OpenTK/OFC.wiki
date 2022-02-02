##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationFenceSync Class
Sync Operations  
```csharp
public class GLOperationFenceSync : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationFenceSync  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)'></a>
***
### GLOperationFenceSync.GLOperationFenceSync(SyncCondition, WaitSyncFlags) Constructor
Make a new fence, with condition and wait flags   
            see <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml</href>
```csharp
public GLOperationFenceSync(OpenTK.Graphics.OpenGL4.SyncCondition synccondition=OpenTK.Graphics.OpenGL4.SyncCondition.SyncGpuCommandsComplete, OpenTK.Graphics.OpenGL4.WaitSyncFlags waitflags=OpenTK.Graphics.OpenGL4.WaitSyncFlags.None);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_synccondition'></a>
`synccondition` [OpenTK.Graphics.OpenGL4.SyncCondition](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.SyncCondition')  
Must be SyncCondition.SyncGpuCommandsComplete
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLOperationFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_waitflags'></a>
`waitflags` [OpenTK.Graphics.OpenGL4.WaitSyncFlags](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.WaitSyncFlags')  
Must be 0
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Condition'></a>
***
### GLOperationFenceSync.Condition Property
The sync condition to apply 
```csharp
public OpenTK.Graphics.OpenGL4.SyncCondition Condition { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.SyncCondition](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.SyncCondition')
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Flags'></a>
***
### GLOperationFenceSync.Flags Property
```csharp
public OpenTK.Graphics.OpenGL4.WaitSyncFlags Flags { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.WaitSyncFlags](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.WaitSyncFlags')
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Sync'></a>
***
### GLOperationFenceSync.Sync Property
The fence sync class 
```csharp
public GLOFC.GL4.GLFenceSync Sync { get; set; }
```
##### Property Value
[GLFenceSync](GL4.GLFenceSync 'GLOFC.GL4.GLFenceSync')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)'></a>
***
### GLOperationFenceSync.ClientWait(ClientWaitSyncFlags, int) Method
Wait for sync  
```csharp
public OpenTK.Graphics.OpenGL4.WaitSyncStatus ClientWait(OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags flags, int timeout);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_flags'></a>
`flags` [OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags](https://www.khronos.org/registry/OpenGL-Refpages/gl4/glClientWaitSync.xhtml 'OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
In nanoseconds!
  
##### Returns
[OpenTK.Graphics.OpenGL4.WaitSyncStatus](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClientWaitSync.xhtml 'OpenTK.Graphics.OpenGL4.WaitSyncStatus')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Dispose()'></a>
***
### GLOperationFenceSync.Dispose() Method
Dispose of fence 
```csharp
public override void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationFenceSync.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)'></a>
***
### GLOperationFenceSync.Get(SyncParameterName) Method
Get the sync status of the fence. 
```csharp
public int[] Get(OpenTK.Graphics.OpenGL4.SyncParameterName paraname=OpenTK.Graphics.OpenGL4.SyncParameterName.SyncStatus);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)_paraname'></a>
`paraname` [OpenTK.Graphics.OpenGL4.SyncParameterName](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetSync.xhtml 'OpenTK.Graphics.OpenGL4.SyncParameterName')  
Get SyncCondition, SyncStatus, SyncFlags or ObjectType. Default is to get sync status
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Returns an array of sync properties. Dependent on fence type
  
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLWait(int)'></a>
***
### GLOperationFenceSync.GLWait(int) Method
```csharp
public void GLWait(int timeout);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationFenceSync_GLWait(int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
