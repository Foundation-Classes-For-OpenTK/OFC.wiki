##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLBuffer Class
Local data block, writable in Vectors etc, supports std140 and std430  
            you can use Allocate then Fill direct  
            or you can use the GL Mapping function which maps the buffer into memory 
```csharp
public class GLBuffer : GLOFC.GL4.GLLayoutStandards,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; GLBuffer  

Derived  
&#8627; [GLDataBlock](GL4.GLDataBlock 'GLOFC.GL4.GLDataBlock')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLBuffer_GLBuffer(bool)'></a>
***
### GLBuffer.GLBuffer(bool) Constructor
Create an empty buffer of this standard, default is std130. Standard defines the layout of members of the buffer. See OpenGL
```csharp
public GLBuffer(bool std430=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_GLBuffer(bool)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_GLBuffer_GLBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)'></a>
***
### GLBuffer.GLBuffer(int, bool, BufferUsageHint) Constructor
Create a buffer of this size, with this standard and hint
```csharp
public GLBuffer(int allocatesize, bool std430=false, OpenTK.Graphics.OpenGL4.BufferUsageHint hint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_GLBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_allocatesize'></a>
`allocatesize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_GLBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLBuffer_GLBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint)_hint'></a>
`hint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
  
  
***
# Fields
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArrayStride'></a>
***
### GLBuffer.WriteIndirectArrayStride Field
Indirect array stride 
```csharp
public const int WriteIndirectArrayStride = 16;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElementsStride'></a>
***
### GLBuffer.WriteIndirectElementsStride Field
Indirect Element stride 
```csharp
public const int WriteIndirectElementsStride = 16;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Properties
<a name='GLOFC_GL4_GLBuffer_Id'></a>
***
### GLBuffer.Id Property
GL ID
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLBuffer_AlignFloat()'></a>
***
### GLBuffer.AlignFloat() Method
Move currentpos onto the alignment 
```csharp
public void AlignFloat();
```
  
<a name='GLOFC_GL4_GLBuffer_AlignMat4()'></a>
***
### GLBuffer.AlignMat4() Method
Move currentpos onto the alignment.  
           std140 dictates mat4 are aligned on vec4 boundaries.  But if your using instance offsets inside a buffer (where your picking 0+instance*sizeofmat4), you may want to align to a Mat4. 
```csharp
public void AlignMat4();
```
  
<a name='GLOFC_GL4_GLBuffer_AlignVec4()'></a>
***
### GLBuffer.AlignVec4() Method
Move currentpos onto the alignment 
```csharp
public void AlignVec4();
```
  
<a name='GLOFC_GL4_GLBuffer_AllocateBytes(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)'></a>
***
### GLBuffer.AllocateBytes(int, BufferUsageHint) Method
Allocate or reallocate buffer size. Call first to set buffer size. Allow for alignment in your size
```csharp
public void AllocateBytes(int bytessize, OpenTK.Graphics.OpenGL4.BufferUsageHint hint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateBytes(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_bytessize'></a>
`bytessize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_AllocateBytes(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_hint'></a>
`hint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(byte__)'></a>
***
### GLBuffer.AllocateFill(byte[]) Method
Allocate and fill with bytes
```csharp
public void AllocateFill(byte[] data);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(byte__)_data'></a>
`data` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(float__)'></a>
***
### GLBuffer.AllocateFill(float[]) Method
Allocate and fill with floats.
```csharp
public void AllocateFill(float[] vertices);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(float__)_vertices'></a>
`vertices` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Matrix4__)'></a>
***
### GLBuffer.AllocateFill(Matrix4[]) Method
Allocate and fill with Matrix4s
```csharp
public void AllocateFill(OpenTK.Matrix4[] mats);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Matrix4__)_mats'></a>
`mats` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector2__)'></a>
***
### GLBuffer.AllocateFill(Vector2[]) Method
Allocate and fill with vector2s.
```csharp
public void AllocateFill(OpenTK.Vector2[] vertices);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector2__)_vertices'></a>
`vertices` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector4__)'></a>
***
### GLBuffer.AllocateFill(Vector4[]) Method
Allocate and fill with Vector4s
```csharp
public void AllocateFill(OpenTK.Vector4[] vertices);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector4__)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector4___OpenTK_Vector2__)'></a>
***
### GLBuffer.AllocateFill(Vector4[], Vector2[]) Method
Allocate and fill with Vector4s and Vector2 text co-ords
```csharp
public void AllocateFill(OpenTK.Vector4[] vertices, OpenTK.Vector2[] tex);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector4___OpenTK_Vector2__)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(OpenTK_Vector4___OpenTK_Vector2__)_tex'></a>
`tex` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(uint__)'></a>
***
### GLBuffer.AllocateFill(uint[]) Method
Allocate and fill with uints
```csharp
public void AllocateFill(uint[] data);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(uint__)_data'></a>
`data` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateFill(ushort__)'></a>
***
### GLBuffer.AllocateFill(ushort[]) Method
Allocate and fill with words.
```csharp
public void AllocateFill(ushort[] words);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateFill(ushort__)_words'></a>
`words` [System.UInt16](https://docs.microsoft.com/en-us/dotnet/api/System.UInt16 'System.UInt16')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_AllocateStartWrite(int)'></a>
***
### GLBuffer.AllocateStartWrite(int) Method
Allocate and start write on buffer 
```csharp
public void AllocateStartWrite(int datasize);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_AllocateStartWrite(int)_datasize'></a>
`datasize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)'></a>
***
### GLBuffer.Bind(IGLVertexArray, int, int, int, int) Method
Bind buffer to vertext array at this bindingindex, with the start position stride and divisor
```csharp
public void Bind(GLOFC.GL4.IGLVertexArray va, int bindingindex, int start, int stride, int divisor=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)_va'></a>
`va` [IGLVertexArray](GL4.IGLVertexArray 'GLOFC.GL4.IGLVertexArray')  
  
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)_start'></a>
`start` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)_stride'></a>
`stride` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Bind(GLOFC_GL4_IGLVertexArray_int_int_int_int)_divisor'></a>
`divisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Bind(int_OpenTK_Graphics_OpenGL4_BufferRangeTarget)'></a>
***
### GLBuffer.Bind(int, BufferRangeTarget) Method
Bing to buffer range target at this binding index
```csharp
public void Bind(int bindingindex, OpenTK.Graphics.OpenGL4.BufferRangeTarget tgr);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Bind(int_OpenTK_Graphics_OpenGL4_BufferRangeTarget)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Bind(int_OpenTK_Graphics_OpenGL4_BufferRangeTarget)_tgr'></a>
`tgr` [OpenTK.Graphics.OpenGL4.BufferRangeTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMapBufferRange.xhtml 'OpenTK.Graphics.OpenGL4.BufferRangeTarget')  
  
  
<a name='GLOFC_GL4_GLBuffer_BindElement()'></a>
***
### GLBuffer.BindElement() Method
Bind buffer to element binding point
```csharp
public void BindElement();
```
  
<a name='GLOFC_GL4_GLBuffer_BindIndirect()'></a>
***
### GLBuffer.BindIndirect() Method
Bind buffer to indirect binding point
```csharp
public void BindIndirect();
```
  
<a name='GLOFC_GL4_GLBuffer_BindParameter()'></a>
***
### GLBuffer.BindParameter() Method
Bind buffer to parameter binding point
```csharp
public void BindParameter();
```
  
<a name='GLOFC_GL4_GLBuffer_BindQuery()'></a>
***
### GLBuffer.BindQuery() Method
Bind to query buffer
```csharp
public void BindQuery();
```
  
<a name='GLOFC_GL4_GLBuffer_BindTransformFeedback(int_int_int_int)'></a>
***
### GLBuffer.BindTransformFeedback(int, int, int, int) Method
Bind buffer to the specific transform feedback buffer object at binding index  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTransformFeedbackBufferBase.xhtml</href>
```csharp
public void BindTransformFeedback(int bindingindex, int xfb=0, int offset=0, int size=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_BindTransformFeedback(int_int_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of binding point within xfb
  
<a name='GLOFC_GL4_GLBuffer_BindTransformFeedback(int_int_int_int)_xfb'></a>
`xfb` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Name of the transformation feeback buffer object. 0 means default transform
  
<a name='GLOFC_GL4_GLBuffer_BindTransformFeedback(int_int_int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Offset into buffer if size != -1
  
<a name='GLOFC_GL4_GLBuffer_BindTransformFeedback(int_int_int_int)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Buffer area allocated. If size == -1, all of buffer
  
  
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)'></a>
***
### GLBuffer.CopyTo(GLBuffer, int, int, int, BufferUsageHint) Method
Copy to another buffer. Other buffer must be Allocated to the size otherpos+length  
```csharp
public void CopyTo(GLOFC.GL4.GLBuffer other, int startpos, int otherpos, int length, OpenTK.Graphics.OpenGL4.BufferUsageHint hint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_other'></a>
`other` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
Other buffer
  
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_startpos'></a>
`startpos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start posiiton in buffer
  
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_otherpos'></a>
`otherpos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Position to store it in other buffer
  
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Copy length
  
<a name='GLOFC_GL4_GLBuffer_CopyTo(GLOFC_GL4_GLBuffer_int_int_int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_hint'></a>
`hint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
  
  
<a name='GLOFC_GL4_GLBuffer_Dispose()'></a>
***
### GLBuffer.Dispose() Method
Dispose buffer on end of use
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(byte___int)'></a>
***
### GLBuffer.Fill(byte[], int) Method
Allocate and fill with bytes, with a definable length.
```csharp
public void Fill(byte[] data, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(byte___int)_data'></a>
`data` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(byte___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(float___int)'></a>
***
### GLBuffer.Fill(float[], int) Method
Fill with floats. length = -1 use floats.length, else take a subset starting at zero index 
```csharp
public void Fill(float[] floats, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(float___int)_floats'></a>
`floats` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(float___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(GLOFC_GLMatrixArray)'></a>
***
### GLBuffer.Fill(GLMatrixArray) Method
Fill with Matrix Array
```csharp
public void Fill(GLOFC.GLMatrixArray a);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(GLOFC_GLMatrixArray)_a'></a>
`a` [GLOFC.GLMatrixArray](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GLMatrixArray 'GLOFC.GLMatrixArray')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Graphics_Color4___int)'></a>
***
### GLBuffer.Fill(Color4[], int) Method
Fill with colours, with a definable length. Length can be bigger than colours. Entries can say repeat colours until filled to entries..
```csharp
public void Fill(OpenTK.Graphics.Color4[] colours, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Graphics_Color4___int)_colours'></a>
`colours` [OpenTK.Graphics.Color4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.Color4 'OpenTK.Graphics.Color4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Graphics_Color4___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int)'></a>
***
### GLBuffer.Fill(Matrix4[], int) Method
AFill with Matrix4s, with a definable length.
```csharp
public void Fill(OpenTK.Matrix4[] mats, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int)_mats'></a>
`mats` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int_int)'></a>
***
### GLBuffer.Fill(Matrix4[], int, int) Method
Fill with Matrix4s, allowing a subset of the matrices to be filled
```csharp
public void Fill(OpenTK.Matrix4[] mats, int sourceoffset, int sourcelength);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int_int)_mats'></a>
`mats` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int_int)_sourceoffset'></a>
`sourceoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Matrix4___int_int)_sourcelength'></a>
`sourcelength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector2___int)'></a>
***
### GLBuffer.Fill(Vector2[], int) Method
Fill with vector2s, with a definable length.
```csharp
public void Fill(OpenTK.Vector2[] vertices, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector2___int)_vertices'></a>
`vertices` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector2___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int)'></a>
***
### GLBuffer.Fill(Vector4[], int) Method
Allocate and fill with vector4s, with a definable length.
```csharp
public void Fill(OpenTK.Vector4[] vertices, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int_int)'></a>
***
### GLBuffer.Fill(Vector4[], int, int) Method
Allocate and fill with Vector4s, allowing a subset of the vertices to be filled
```csharp
public void Fill(OpenTK.Vector4[] vertices, int sourceoffset, int sourcelength);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int_int)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int_int)_sourceoffset'></a>
`sourceoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(OpenTK_Vector4___int_int)_sourcelength'></a>
`sourcelength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(uint___int)'></a>
***
### GLBuffer.Fill(uint[], int) Method
Allocate and fill with uints, with a definable length.
```csharp
public void Fill(uint[] data, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(uint___int)_data'></a>
`data` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(uint___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Fill(ushort___int)'></a>
***
### GLBuffer.Fill(ushort[], int) Method
Fill with ushort, with a definable length.
```csharp
public void Fill(ushort[] words, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Fill(ushort___int)_words'></a>
`words` [System.UInt16](https://docs.microsoft.com/en-us/dotnet/api/System.UInt16 'System.UInt16')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Fill(ushort___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_FillPacked2vec(OpenTK_Vector3___OpenTK_Vector3_float)'></a>
***
### GLBuffer.FillPacked2vec(Vector3[], Vector3, float) Method
Fill with packed Vector3s, with an offset and mult to scale them before compressing into 10:11:11 
```csharp
public void FillPacked2vec(OpenTK.Vector3[] vertices, OpenTK.Vector3 offsets, float mult);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_FillPacked2vec(OpenTK_Vector3___OpenTK_Vector3_float)_vertices'></a>
`vertices` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_FillPacked2vec(OpenTK_Vector3___OpenTK_Vector3_float)_offsets'></a>
`offsets` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLBuffer_FillPacked2vec(OpenTK_Vector3___OpenTK_Vector3_float)_mult'></a>
`mult` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesBytes(int_uint)'></a>
***
### GLBuffer.FillRectangularIndicesBytes(int, uint) Method
Fill with Rectangular byte indexes, reccount number with a restart between each one 
```csharp
public void FillRectangularIndicesBytes(int reccount, uint restartindex=255u);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesBytes(int_uint)_reccount'></a>
`reccount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesBytes(int_uint)_restartindex'></a>
`restartindex` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
  
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesShort(int_uint)'></a>
***
### GLBuffer.FillRectangularIndicesShort(int, uint) Method
Fill with Rectangular short indexes, reccount number with a restart between each one 
```csharp
public void FillRectangularIndicesShort(int reccount, uint restartindex=65535u);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesShort(int_uint)_reccount'></a>
`reccount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_FillRectangularIndicesShort(int_uint)_restartindex'></a>
`restartindex` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
  
<a name='GLOFC_GL4_GLBuffer_ReadBuffer(int_int)'></a>
***
### GLBuffer.ReadBuffer(int, int) Method
Read buffer as bytes, at offset and len
```csharp
public byte[] ReadBuffer(int offset, int len);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadBuffer(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadBuffer(int_int)_len'></a>
`len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadBytes(int)'></a>
***
### GLBuffer.ReadBytes(int) Method
Read number of bytes
```csharp
public byte[] ReadBytes(int size);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadBytes(int)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloat()'></a>
***
### GLBuffer.ReadFloat() Method
Read Float
```csharp
public float ReadFloat();
```
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_bool)'></a>
***
### GLBuffer.ReadFloats(int, bool) Method
Read number of floats. Optionally ignore std alignment
```csharp
public float[] ReadFloats(int count, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_bool)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_int_bool)'></a>
***
### GLBuffer.ReadFloats(int, int, bool) Method
Read buffer as floats, at offset and number, with optionally ignoring alignment
```csharp
public float[] ReadFloats(int offset, int number, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_int_bool)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_int_bool)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadFloats(int_int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInt()'></a>
***
### GLBuffer.ReadInt() Method
Read Int
```csharp
public int ReadInt();
```
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInt(int)'></a>
***
### GLBuffer.ReadInt(int) Method
Read buffer as a int
```csharp
public int ReadInt(int offset);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadInt(int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_bool)'></a>
***
### GLBuffer.ReadInts(int, bool) Method
Read number of integers. Optionally ignore std alignment
```csharp
public int[] ReadInts(int count, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_bool)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_int_bool)'></a>
***
### GLBuffer.ReadInts(int, int, bool) Method
Read buffer as ints, at offset and number, with optionally ignoring alignment
```csharp
public int[] ReadInts(int offset, int number, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_int_bool)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_int_bool)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadInts(int_int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLong()'></a>
***
### GLBuffer.ReadLong() Method
Read Long
```csharp
public long ReadLong();
```
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_bool)'></a>
***
### GLBuffer.ReadLongs(int, bool) Method
Read number of longs. Optionally ignore std alignment
```csharp
public long[] ReadLongs(int count, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_bool)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_int_bool)'></a>
***
### GLBuffer.ReadLongs(int, int, bool) Method
Read buffer as longs, at offset and number, with optionally ignoring alignment
```csharp
public long[] ReadLongs(int offset, int number, bool ignorestd130=false);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_int_bool)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_int_bool)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadLongs(int_int_bool)_ignorestd130'></a>
`ignorestd130` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4()'></a>
***
### GLBuffer.ReadMatrix4() Method
Read Matrix4
```csharp
public OpenTK.Matrix4 ReadMatrix4();
```
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4s(int)'></a>
***
### GLBuffer.ReadMatrix4s(int) Method
Read number of Matrix4s
```csharp
public OpenTK.Matrix4[] ReadMatrix4s(int count);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4s(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4s(int_int)'></a>
***
### GLBuffer.ReadMatrix4s(int, int) Method
Read buffer as Matrix4 arrays, at offset and number
```csharp
public OpenTK.Matrix4[] ReadMatrix4s(int offset, int number);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4s(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadMatrix4s(int_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector2s(int)'></a>
***
### GLBuffer.ReadVector2s(int) Method
Read number of Vector2s
```csharp
public OpenTK.Vector2[] ReadVector2s(int count);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector2s(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector2s(int_int)'></a>
***
### GLBuffer.ReadVector2s(int, int) Method
Read buffer as Vector2 arrays, at offset and number
```csharp
public OpenTK.Vector2[] ReadVector2s(int offset, int number);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector2s(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector2s(int_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3s(int)'></a>
***
### GLBuffer.ReadVector3s(int) Method
Read number of Vector3s
```csharp
public OpenTK.Vector3[] ReadVector3s(int count);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector3s(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3s(int_int)'></a>
***
### GLBuffer.ReadVector3s(int, int) Method
Read buffer as Vector3 arrays (packed at Vector4 spacing), at offset and number
```csharp
public OpenTK.Vector3[] ReadVector3s(int offset, int number);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector3s(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3s(int_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3sPacked(int)'></a>
***
### GLBuffer.ReadVector3sPacked(int) Method
Read number of Vector3s packed into 12 byte strides. Varyings seem to write vector3 tightly packed
```csharp
public OpenTK.Vector3[] ReadVector3sPacked(int count);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector3sPacked(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3sPacked(int_int)'></a>
***
### GLBuffer.ReadVector3sPacked(int, int) Method
Read buffer as Vector3 arrays, packed at 12 spacing, at offset and number.  Varyings seem to write vector3 packed
```csharp
public OpenTK.Vector3[] ReadVector3sPacked(int offset, int number);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector3sPacked(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector3sPacked(int_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector4()'></a>
***
### GLBuffer.ReadVector4() Method
Read Vector4
```csharp
public OpenTK.Vector4 ReadVector4();
```
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector4s(int)'></a>
***
### GLBuffer.ReadVector4s(int) Method
Read number of Vector4s
```csharp
public OpenTK.Vector4[] ReadVector4s(int count);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector4s(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector4s(int_int)'></a>
***
### GLBuffer.ReadVector4s(int, int) Method
Read buffer as Vector4 arrays, at offset and number
```csharp
public OpenTK.Vector4[] ReadVector4s(int offset, int number);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ReadVector4s(int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_ReadVector4s(int_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_ResetFillPos(int)'></a>
***
### GLBuffer.ResetFillPos(int) Method
Reset the fill position to this value
```csharp
public void ResetFillPos(int pos=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_ResetFillPos(int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Resize(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)'></a>
***
### GLBuffer.Resize(int, BufferUsageHint) Method
Resize the buffer. Note this results in a new GL Buffer, so any VertexArrays will need remaking. Also note the Positions are maintained, you may want to delete those manually.  
```csharp
public void Resize(int newlength, OpenTK.Graphics.OpenGL4.BufferUsageHint hint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Resize(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_newlength'></a>
`newlength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Resize(int_OpenTK_Graphics_OpenGL4_BufferUsageHint)_hint'></a>
`hint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
  
  
<a name='GLOFC_GL4_GLBuffer_Skip(int)'></a>
***
### GLBuffer.Skip(int) Method
Skip pointer forward 
```csharp
public void Skip(int p);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Skip(int)_p'></a>
`p` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_StartRead(int_int)'></a>
***
### GLBuffer.StartRead(int, int) Method
Start read on definable area  
```csharp
public void StartRead(int fillpos, int datasize=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_StartRead(int_int)_fillpos'></a>
`fillpos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_StartRead(int_int)_datasize'></a>
`datasize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_StartWrite(int_int_OpenTK_Graphics_OpenGL4_BufferAccessMask)'></a>
***
### GLBuffer.StartWrite(int, int, BufferAccessMask) Method
Begin a write. Select position and size. (datasize=0=all buffer).    
            Buffer access mask decides what to keep about the range, default is to wipe the mapped area. Use 0 in bam not to do this. Trap for young players here
```csharp
public void StartWrite(int fillpos, int datasize=0, OpenTK.Graphics.OpenGL4.BufferAccessMask bufferaccessmask=OpenTK.Graphics.OpenGL4.BufferAccessMask.MapInvalidateRangeBit);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_StartWrite(int_int_OpenTK_Graphics_OpenGL4_BufferAccessMask)_fillpos'></a>
`fillpos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_StartWrite(int_int_OpenTK_Graphics_OpenGL4_BufferAccessMask)_datasize'></a>
`datasize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_StartWrite(int_int_OpenTK_Graphics_OpenGL4_BufferAccessMask)_bufferaccessmask'></a>
`bufferaccessmask` [OpenTK.Graphics.OpenGL4.BufferAccessMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMapBuffer.xhtml 'OpenTK.Graphics.OpenGL4.BufferAccessMask')  
  
  
<a name='GLOFC_GL4_GLBuffer_StopReadWrite()'></a>
***
### GLBuffer.StopReadWrite() Method
Stop a read or write sequence, release buffer back to use 
```csharp
public void StopReadWrite();
```
  
<a name='GLOFC_GL4_GLBuffer_UnbindQuery()'></a>
***
### GLBuffer.UnbindQuery() Method
Unbinds from query buffer
```csharp
public static void UnbindQuery();
```
  
<a name='GLOFC_GL4_GLBuffer_UnbindTransformFeedback(int_int)'></a>
***
### GLBuffer.UnbindTransformFeedback(int, int) Method
Unbind from the default (xfb=0) or specific transform feedback buffer object 
```csharp
public static void UnbindTransformFeedback(int index, int xfb=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_UnbindTransformFeedback(int_int)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_UnbindTransformFeedback(int_int)_xfb'></a>
`xfb` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(byte)'></a>
***
### GLBuffer.Write(byte) Method
Write a byte 
```csharp
public void Write(byte v);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(byte)_v'></a>
`v` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(byte___int)'></a>
***
### GLBuffer.Write(byte[], int) Method
Write an byte array with a defined length 
```csharp
public void Write(byte[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(byte___int)_a'></a>
`a` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(byte___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(float)'></a>
***
### GLBuffer.Write(float) Method
Write a float 
```csharp
public void Write(float v);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(float)_v'></a>
`v` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(float___int)'></a>
***
### GLBuffer.Write(float[], int) Method
Write to area with defined repeat
```csharp
public void Write(float[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(float___int)_a'></a>
`a` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(float___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(float___int_int)'></a>
***
### GLBuffer.Write(float[], int, int) Method
Write a float array of length and offset
```csharp
public void Write(float[] a, int length, int sourceoffset=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(float___int_int)_a'></a>
`a` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(float___int_int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Write(float___int_int)_sourceoffset'></a>
`sourceoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(int)'></a>
***
### GLBuffer.Write(int) Method
Write an integer 
```csharp
public void Write(int v);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(int)_v'></a>
`v` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(int_float__)'></a>
***
### GLBuffer.Write(int, float[]) Method
Write to buffer at an arbitary offset in the window a float array. Current position is not changed. 
```csharp
public void Write(int offset, float[] a);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(int_float__)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Write(int_float__)_a'></a>
`a` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(int___int)'></a>
***
### GLBuffer.Write(int[], int) Method
Write an integer array with a defined length 
```csharp
public void Write(int[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(int___int)_a'></a>
`a` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(int___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(long)'></a>
***
### GLBuffer.Write(long) Method
Wrire a long 
```csharp
public void Write(long v);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(long)_v'></a>
`v` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(long___int)'></a>
***
### GLBuffer.Write(long[], int) Method
Write an long array with a defined length  
```csharp
public void Write(long[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(long___int)_a'></a>
`a` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(long___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Matrix4_int)'></a>
***
### GLBuffer.Write(Matrix4, int) Method
Write to buffer with defined repeat
```csharp
public void Write(OpenTK.Matrix4 mat, int repeat=1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Matrix4_int)_mat'></a>
`mat` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Matrix4_int)_repeat'></a>
`repeat` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector3_float)'></a>
***
### GLBuffer.Write(Vector3, float) Method
Write to buffer a Vector4 with a Vector3 and a float 
```csharp
public void Write(OpenTK.Vector3 mat, float vec4other);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector3_float)_mat'></a>
`mat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector3_float)_vec4other'></a>
`vec4other` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector4_int)'></a>
***
### GLBuffer.Write(Vector4, int) Method
Write to buffer with defined repeat
```csharp
public void Write(OpenTK.Vector4 v4, int repeat=1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector4_int)_v4'></a>
`v4` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GL4_GLBuffer_Write(OpenTK_Vector4_int)_repeat'></a>
`repeat` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(short)'></a>
***
### GLBuffer.Write(short) Method
Write a short 
```csharp
public void Write(short v);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(short)_v'></a>
`v` [System.Int16](https://docs.microsoft.com/en-us/dotnet/api/System.Int16 'System.Int16')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(short___int)'></a>
***
### GLBuffer.Write(short[], int) Method
Write an short array with a defined length 
```csharp
public void Write(short[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(short___int)_a'></a>
`a` [System.Int16](https://docs.microsoft.com/en-us/dotnet/api/System.Int16 'System.Int16')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_Write(short___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Write(System_Drawing_Rectangle)'></a>
***
### GLBuffer.Write(Rectangle) Method
Write to buffer a rectangle as a Vector4 
```csharp
public void Write(System.Drawing.Rectangle r);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Write(System_Drawing_Rectangle)_r'></a>
`r` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_GLBuffer_WriteCont(float___int)'></a>
***
### GLBuffer.WriteCont(float[], int) Method
Write to area without checking for alignment/stride a float array of defined length
```csharp
public void WriteCont(float[] a, int length=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_WriteCont(float___int)_a'></a>
`a` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLBuffer_WriteCont(float___int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArray(int_int_int_int)'></a>
***
### GLBuffer.WriteIndirectArray(int, int, int, int) Method
Write an Indirect Array draw command to the buffer  
           if you use it, MultiDrawCountStride = 16
```csharp
public void WriteIndirectArray(int vertexcount, int instancecount=1, int firstvertex=0, int baseinstance=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArray(int_int_int_int)_vertexcount'></a>
`vertexcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArray(int_int_int_int)_instancecount'></a>
`instancecount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArray(int_int_int_int)_firstvertex'></a>
`firstvertex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectArray(int_int_int_int)_baseinstance'></a>
`baseinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)'></a>
***
### GLBuffer.WriteIndirectElements(int, int, int, int, int) Method
Write an Indirect Element draw command to the buffer  
           if you use it, MultiDrawCountStride = 20
```csharp
public void WriteIndirectElements(int vertexcount, int instancecount=1, int firstindex=0, int basevertex=0, int baseinstance=0);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)_vertexcount'></a>
`vertexcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)_instancecount'></a>
`instancecount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)_firstindex'></a>
`firstindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)_basevertex'></a>
`basevertex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_WriteIndirectElements(int_int_int_int_int)_baseinstance'></a>
`baseinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_Zero(int_int)'></a>
***
### GLBuffer.Zero(int, int) Method
Zero the buffer from this position and length
```csharp
public void Zero(int pos, int length);
```
##### Parameters
<a name='GLOFC_GL4_GLBuffer_Zero(int_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLBuffer_Zero(int_int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLBuffer_ZeroBuffer()'></a>
***
### GLBuffer.ZeroBuffer() Method
Zero the buffer
```csharp
public void ZeroBuffer();
```
  
