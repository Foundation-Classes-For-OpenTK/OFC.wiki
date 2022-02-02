##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Buffers](GLOFC-Class-List#GLOFC_GL4_Buffers 'GLOFC.GL4.Buffers')
***
### GLSetOfMatrixBufferWithGenerations Class
Class holds a set of GLMatrixBufferWithGenerations   
You can delete by tag name or clear all  
You can delete by generation  
```csharp
public class GLSetOfMatrixBufferWithGenerations :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLSetOfMatrixBufferWithGenerations  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_GLSetOfMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)'></a>
***
### GLSetOfMatrixBufferWithGenerations.GLSetOfMatrixBufferWithGenerations(GLItemsList, int) Constructor
Constructor  
```csharp
public GLSetOfMatrixBufferWithGenerations(GLOFC.GL4.GLItemsList items, int matricesperbuffer);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_GLSetOfMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)_items'></a>
`items` [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
Item list to create buffers on
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_GLSetOfMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)_matricesperbuffer'></a>
`matricesperbuffer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of matrices per buffer
  
  
***
# Properties
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_AddedNewGroup'></a>
***
### GLSetOfMatrixBufferWithGenerations.AddedNewGroup Property
Callback indicating new group added 
```csharp
public System.Action<int,GLOFC.GL4.GLBuffer> AddedNewGroup { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_CurrentGeneration'></a>
***
### GLSetOfMatrixBufferWithGenerations.CurrentGeneration Property
Current generation 
```csharp
public uint CurrentGeneration { get; set; }
```
##### Property Value
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Matricesperbuffer'></a>
***
### GLSetOfMatrixBufferWithGenerations.Matricesperbuffer Property
Maximum number of entries per buffer 
```csharp
public int Matricesperbuffer { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_TagCount'></a>
***
### GLSetOfMatrixBufferWithGenerations.TagCount Property
Number of tags defined
```csharp
public int TagCount { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4)'></a>
***
### GLSetOfMatrixBufferWithGenerations.Add(object, IDisposable, Matrix4) Method
Add an entry to the set  
```csharp
public System.Tuple<int,int,int> Add(object tag, System.IDisposable data, OpenTK.Matrix4 mat);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User defined tag, may be null
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4)_data'></a>
`data` [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
Disposable data to store, may be null
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4)_mat'></a>
`mat` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
Matrix
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')  
Returns tuple with group, pos, total count of group
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Clear()'></a>
***
### GLSetOfMatrixBufferWithGenerations.Clear() Method
Clear all 
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Dispose()'></a>
***
### GLSetOfMatrixBufferWithGenerations.Dispose() Method
Dispose of this set 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Exist(object)'></a>
***
### GLSetOfMatrixBufferWithGenerations.Exist(object) Method
Does this tag exist? 
```csharp
public bool Exist(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Exist(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_GetMatrix(object)'></a>
***
### GLSetOfMatrixBufferWithGenerations.GetMatrix(object) Method
Get Matrix. If does not exist, return empty matrix
```csharp
public OpenTK.Matrix4 GetMatrix(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_GetMatrix(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Remove(object)'></a>
***
### GLSetOfMatrixBufferWithGenerations.Remove(object) Method
Remove this tag, true if done 
```csharp
public bool Remove(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_Remove(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)'></a>
***
### GLSetOfMatrixBufferWithGenerations.RemoveGeneration(uint, HashSet&lt;object&gt;) Method
Remove all entries up and including this generation from the buffer, except for tags in the keeplist 
```csharp
public uint RemoveGeneration(uint removegenerationbelow, System.Collections.Generic.HashSet<object> keeplist=null);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)_removegenerationbelow'></a>
`removegenerationbelow` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)_keeplist'></a>
`keeplist` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
  
##### Returns
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_SetVisibilityRotation(object_float)'></a>
***
### GLSetOfMatrixBufferWithGenerations.SetVisibilityRotation(object, float) Method
Set visibility and rotation of a tag, true if done 
```csharp
public bool SetVisibilityRotation(object tag, float ctrl);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_SetVisibilityRotation(object_float)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations_SetVisibilityRotation(object_float)_ctrl'></a>
`ctrl` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
