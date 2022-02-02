##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Buffers](GLOFC-Class-List#GLOFC_GL4_Buffers 'GLOFC.GL4.Buffers')
***
### GLMatrixBufferWithGenerations Class
Class holds a Buffer, filled with Matrices. Used normally by GLPLVertexShaderQuadTextureWithMatrixTranslation  
[0,3] = image index, [1,3] = ctrl word ( less than 0 not shown, 0++ ctrl as per GLPL)  
You can delete by tag name or clear all  
You can delete by generation  
```csharp
public class GLMatrixBufferWithGenerations :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMatrixBufferWithGenerations  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_GLMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)'></a>
***
### GLMatrixBufferWithGenerations.GLMatrixBufferWithGenerations(GLItemsList, int) Constructor
Construct, on an item list, a buffer with this size 
```csharp
public GLMatrixBufferWithGenerations(GLOFC.GL4.GLItemsList items, int maximumsize);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_GLMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)_items'></a>
`items` [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_GLMatrixBufferWithGenerations(GLOFC_GL4_GLItemsList_int)_maximumsize'></a>
`maximumsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Count'></a>
***
### GLMatrixBufferWithGenerations.Count Property
Number of entries 
```csharp
public int Count { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Deleted'></a>
***
### GLMatrixBufferWithGenerations.Deleted Property
Now many are deleted in the list 
```csharp
public int Deleted { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Left'></a>
***
### GLMatrixBufferWithGenerations.Left Property
Entries left
```csharp
public int Left { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_MatrixBuffer'></a>
***
### GLMatrixBufferWithGenerations.MatrixBuffer Property
The matrix buffer itself 
```csharp
public GLOFC.GL4.GLBuffer MatrixBuffer { get; set; }
```
##### Property Value
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Max'></a>
***
### GLMatrixBufferWithGenerations.Max Property
Maximum size 
```csharp
public int Max { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4_uint)'></a>
***
### GLMatrixBufferWithGenerations.Add(object, IDisposable, Matrix4, uint) Method
Add an entry to the buffer  
```csharp
public int Add(object tag, System.IDisposable data, OpenTK.Matrix4 matrix, uint generation);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4_uint)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
User tag to identify the entry, may be null
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4_uint)_data'></a>
`data` [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
User disposable data to hold for this entry, may be null
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4_uint)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
Matrix to store
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Add(object_System_IDisposable_OpenTK_Matrix4_uint)_generation'></a>
`generation` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Generation of matrix
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
return position added as index.
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Clear()'></a>
***
### GLMatrixBufferWithGenerations.Clear() Method
Clear all entries (all entries are nulled except matrix[1,3] is set to -1)
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_Dispose()'></a>
***
### GLMatrixBufferWithGenerations.Dispose() Method
Dispose of the buffer 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_GetMatrix(int)'></a>
***
### GLMatrixBufferWithGenerations.GetMatrix(int) Method
Get Matrix. If does not exist, return empty matrix
```csharp
public OpenTK.Matrix4 GetMatrix(int i);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_GetMatrix(int)_i'></a>
`i` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveAt(int)'></a>
***
### GLMatrixBufferWithGenerations.RemoveAt(int) Method
Remove entry at position (entry is nulled except matrix[1,3] is set to -1)
```csharp
public bool RemoveAt(int i);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveAt(int)_i'></a>
`i` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveGeneration(uint_uint_System_Collections_Generic_Dictionary_object_System_Tuple_GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_int___System_Collections_Generic_HashSet_object_)'></a>
***
### GLMatrixBufferWithGenerations.RemoveGeneration(uint, uint, Dictionary&lt;object,Tuple&lt;GLMatrixBufferWithGenerations,int&gt;&gt;, HashSet&lt;object&gt;) Method
Remove a generation from the buffer  
```csharp
public uint RemoveGeneration(uint removegeneration, uint currentgeneration, System.Collections.Generic.Dictionary<object,System.Tuple<GLOFC.GL4.Buffers.GLMatrixBufferWithGenerations,int>> tagtoentries, System.Collections.Generic.HashSet<object> keeplist=null);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveGeneration(uint_uint_System_Collections_Generic_Dictionary_object_System_Tuple_GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_int___System_Collections_Generic_HashSet_object_)_removegeneration'></a>
`removegeneration` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Remove all generations less or equal to this generation
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveGeneration(uint_uint_System_Collections_Generic_Dictionary_object_System_Tuple_GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_int___System_Collections_Generic_HashSet_object_)_currentgeneration'></a>
`currentgeneration` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Current generation
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveGeneration(uint_uint_System_Collections_Generic_Dictionary_object_System_Tuple_GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_int___System_Collections_Generic_HashSet_object_)_tagtoentries'></a>
`tagtoentries` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[GLMatrixBufferWithGenerations](GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations 'GLOFC.GL4.Buffers.GLMatrixBufferWithGenerations')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
Tag to entry list to update on removal of each item, this tag is removed from this list on removal
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_RemoveGeneration(uint_uint_System_Collections_Generic_Dictionary_object_System_Tuple_GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_int___System_Collections_Generic_HashSet_object_)_keeplist'></a>
`keeplist` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
if keeplist is set, and its in the list, the generation is reset to currentgeneration and its kept
  
##### Returns
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
return relative index giving the different between the current gen and the maximum generation found
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_SetVisibilityRotation(int_float)'></a>
***
### GLMatrixBufferWithGenerations.SetVisibilityRotation(int, float) Method
Set the visibility and rotation of a matrix
```csharp
public bool SetVisibilityRotation(int i, float ctrl);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_SetVisibilityRotation(int_float)_i'></a>
`i` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations_SetVisibilityRotation(int_float)_ctrl'></a>
`ctrl` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
