##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLFenceSync Class
Fence Functions  
```csharp
public class GLFenceSync :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLFenceSync  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLFenceSync_GLFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)'></a>
***
### GLFenceSync.GLFenceSync(SyncCondition, WaitSyncFlags) Constructor
Make a new fence, with condition and wait flags   
            see <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml</href>
```csharp
public GLFenceSync(OpenTK.Graphics.OpenGL4.SyncCondition synccondition=OpenTK.Graphics.OpenGL4.SyncCondition.SyncGpuCommandsComplete, OpenTK.Graphics.OpenGL4.WaitSyncFlags waitflags=OpenTK.Graphics.OpenGL4.WaitSyncFlags.None);
```
##### Parameters
<a name='GLOFC_GL4_GLFenceSync_GLFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_synccondition'></a>
`synccondition` [OpenTK.Graphics.OpenGL4.SyncCondition](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.SyncCondition')  
Must be SyncCondition.SyncGpuCommandsComplete
  
<a name='GLOFC_GL4_GLFenceSync_GLFenceSync(OpenTK_Graphics_OpenGL4_SyncCondition_OpenTK_Graphics_OpenGL4_WaitSyncFlags)_waitflags'></a>
`waitflags` [OpenTK.Graphics.OpenGL4.WaitSyncFlags](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glFenceSync.xhtml 'OpenTK.Graphics.OpenGL4.WaitSyncFlags')  
Must be 0
  
  
***
# Properties
<a name='GLOFC_GL4_GLFenceSync_Id'></a>
***
### GLFenceSync.Id Property
GL ID 
```csharp
public System.IntPtr Id { get; set; }
```
##### Property Value
[System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')
  
***
# Methods
<a name='GLOFC_GL4_GLFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)'></a>
***
### GLFenceSync.ClientWait(ClientWaitSyncFlags, int) Method
Wait for fence  
```csharp
public OpenTK.Graphics.OpenGL4.WaitSyncStatus ClientWait(OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags flags, int timeout);
```
##### Parameters
<a name='GLOFC_GL4_GLFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_flags'></a>
`flags` [OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags](https://www.khronos.org/registry/OpenGL-Refpages/gl4/glClientWaitSync.xhtml 'OpenTK.Graphics.OpenGL4.ClientWaitSyncFlags')  
Only None or SyncFlushCommandsBit
  
<a name='GLOFC_GL4_GLFenceSync_ClientWait(OpenTK_Graphics_OpenGL4_ClientWaitSyncFlags_int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
In nanoseconds!
  
##### Returns
[OpenTK.Graphics.OpenGL4.WaitSyncStatus](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClientWaitSync.xhtml 'OpenTK.Graphics.OpenGL4.WaitSyncStatus')  
Wait state (AlreadySignalled (pre signalled),Expired (timeout),Satisfied (signalled during timeout), Failed)
  
<a name='GLOFC_GL4_GLFenceSync_Dispose()'></a>
***
### GLFenceSync.Dispose() Method
Dispose of this fence 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)'></a>
***
### GLFenceSync.Get(SyncParameterName) Method
Get the sync status of the fence. 
```csharp
public int[] Get(OpenTK.Graphics.OpenGL4.SyncParameterName paraname=OpenTK.Graphics.OpenGL4.SyncParameterName.SyncStatus);
```
##### Parameters
<a name='GLOFC_GL4_GLFenceSync_Get(OpenTK_Graphics_OpenGL4_SyncParameterName)_paraname'></a>
`paraname` [OpenTK.Graphics.OpenGL4.SyncParameterName](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetSync.xhtml 'OpenTK.Graphics.OpenGL4.SyncParameterName')  
Get SyncCondition, SyncStatus, SyncFlags or ObjectType. Default is to get sync status
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Returns an array of sync properties. Dependent on fence type
  
<a name='GLOFC_GL4_GLFenceSync_GLWait(int)'></a>
***
### GLFenceSync.GLWait(int) Method
Wait for sync  
```csharp
public void GLWait(int timeout);
```
##### Parameters
<a name='GLOFC_GL4_GLFenceSync_GLWait(int)_timeout'></a>
`timeout` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
In nanoseconds!
  
  
