##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Buffers](GLOFC-Class-List#GLOFC_GL4_Buffers 'GLOFC.GL4.Buffers')
***
### GLVertexBufferIndirect Class
Class holds a buffer for a vertex, and an set of indirect buffers, both have a defined size   
you can add updates to it and remove sections by index  
```csharp
public class GLVertexBufferIndirect
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLVertexBufferIndirect  
***
# Constructors
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)'></a>
***
### GLVertexBufferIndirect.GLVertexBufferIndirect(GLItemsList, int, int, bool, BufferUsageHint) Constructor
Constructor  
```csharp
public GLVertexBufferIndirect(GLOFC.GL4.GLItemsList items, int vertsize, int indirectsize, bool std430=false, OpenTK.Graphics.OpenGL4.BufferUsageHint bufferusagehint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_items'></a>
`items` [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
Item list to store buffers into
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_vertsize'></a>
`vertsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Size of vertex buffer
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_indirectsize'></a>
`indirectsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Size of indirect buffer
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Std430 layout
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_GLVertexBufferIndirect(GLOFC_GL4_GLItemsList_int_int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_bufferusagehint'></a>
`bufferusagehint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
Buffer usage hint
  
  
***
# Properties
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Indirects'></a>
***
### GLVertexBufferIndirect.Indirects Property
List of indirect buffers created
```csharp
public System.Collections.Generic.List<GLOFC.GL4.GLBuffer> Indirects { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Vertex'></a>
***
### GLVertexBufferIndirect.Vertex Property
Buffer holding vertex
```csharp
public GLOFC.GL4.GLBuffer Vertex { get; set; }
```
##### Property Value
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')
  
***
# Methods
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)'></a>
***
### GLVertexBufferIndirect.Fill(Matrix4[], int, int, int, int, int, int, int) Method
Fill vertex buffer with Matrix4's, and write an indirect to indirectbuffer N   
```csharp
public bool Fill(OpenTK.Matrix4[] mats, int sourceoffset, int sourcelength, int indirectbuffer, int vertexcount=-1, int vertexbaseindex=0, int ic=1, int baseinstance=-1);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_mats'></a>
`mats` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of matrices to store
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_sourceoffset'></a>
`sourceoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_sourcelength'></a>
`sourcelength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Length of store
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_indirectbuffer'></a>
`indirectbuffer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Which indirect buffer to store indexes into
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_vertexcount'></a>
`vertexcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If greater or equal to zero, use this count for indirects, else user source length
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_vertexbaseindex'></a>
`vertexbaseindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Vertex base index for indirect
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Instance count for indirect
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Matrix4___int_int_int_int_int_int_int)_baseinstance'></a>
`baseinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If greater or equal to zero, use this, else estimate the base instance number based on vertex position. 
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if filled
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)'></a>
***
### GLVertexBufferIndirect.Fill(Vector4[], int, int, int, int, int, int, int) Method
Fill vertex buffer with vector4's, and write an indirect to indirectbuffer N   
```csharp
public bool Fill(OpenTK.Vector4[] vertices, int sourceoffset, int sourcelength, int indirectbuffer, int vertexcount=-1, int vertexbaseindex=0, int ic=1, int baseinstance=-1);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of vertices to store
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_sourceoffset'></a>
`sourceoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_sourcelength'></a>
`sourcelength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Length of store
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_indirectbuffer'></a>
`indirectbuffer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Which indirect buffer to store indexes into
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_vertexcount'></a>
`vertexcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If greater or equal to zero, use this count for indirects, else user source length
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_vertexbaseindex'></a>
`vertexbaseindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Vertex base index for indirect
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Instance count for indirect
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Fill(OpenTK_Vector4___int_int_int_int_int_int_int)_baseinstance'></a>
`baseinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If greater or equal to zero, use this, else estimate the base instance number based on vertex position. 
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if filled
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Remove(int_int)'></a>
***
### GLVertexBufferIndirect.Remove(int, int) Method
Remove this indirect from this indirect buffer  
```csharp
public bool Remove(int indirectnumber, int indirectbuffer);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Remove(int_int)_indirectnumber'></a>
`indirectnumber` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The indirect number in the buffer
  
<a name='GLOFC_GL4_Buffers_GLVertexBufferIndirect_Remove(int_int)_indirectbuffer'></a>
`indirectbuffer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The indirect buffer number
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
