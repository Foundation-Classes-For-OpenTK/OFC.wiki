##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLVertexArray Class
Vertex Array indicate binding of buffers to draws. Mapping is usually dealt with by GLRenderableItem static setup functions.  
```csharp
public class GLVertexArray :
GLOFC.GL4.IGLVertexArray,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLVertexArray  

Implements [IGLVertexArray](GL4.IGLVertexArray 'GLOFC.GL4.IGLVertexArray'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLVertexArray_GLVertexArray()'></a>
***
### GLVertexArray.GLVertexArray() Constructor
Construct a vertex array 
```csharp
public GLVertexArray();
```
  
***
# Properties
<a name='GLOFC_GL4_GLVertexArray_Id'></a>
***
### GLVertexArray.Id Property
GL ID
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLVertexArray#GLOFC.GL4.IGLVertexArray.Id 'GLOFC.GL4.IGLVertexArray.Id')  
  
***
# Methods
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)'></a>
***
### GLVertexArray.Attribute(int, int, int, VertexAttribType, int, int) Method
Set up a mapping beterrn the binding index, attribindex and indicate components, type, offset and divisor  
```csharp
public void Attribute(int bindingindex, int attribindex, int components, OpenTK.Graphics.OpenGL4.VertexAttribType vat, int reloffset=0, int divisor=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding index to map
  
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_attribindex'></a>
`attribindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Attribute to use in GLSL to access this data
  
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_components'></a>
`components` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of components per
  
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_vat'></a>
`vat` [OpenTK.Graphics.OpenGL4.VertexAttribType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glVertexAttribFormat.xhtml 'OpenTK.Graphics.OpenGL4.VertexAttribType')  
Type and size of component (Byte,Int,Float etc)
  
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_reloffset'></a>
`reloffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The offset, measured in basic machine units of the first element relative to the start of the vertex buffer binding this attribute fetches from.
  
<a name='GLOFC_GL4_GLVertexArray_Attribute(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_divisor'></a>
`divisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
For instancing, set to >0 for instance dividing of the data
  
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)'></a>
***
### GLVertexArray.AttributeI(int, int, int, VertexAttribType, int, int) Method
```csharp
public void AttributeI(int bindingindex, int attribindex, int components, OpenTK.Graphics.OpenGL4.VertexAttribType vat, int reloffset=0, int divisor=-1);
```
##### Parameters
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding index to map
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_attribindex'></a>
`attribindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Attribute to use in GLSL to access this data
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_components'></a>
`components` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of components per
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_vat'></a>
`vat` [OpenTK.Graphics.OpenGL4.VertexAttribType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glVertexAttribFormat.xhtml 'OpenTK.Graphics.OpenGL4.VertexAttribType')  
Type and size of component (Byte,Int,Float etc)
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_reloffset'></a>
`reloffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The offset, measured in basic machine units of the first element relative to the start of the vertex buffer binding this attribute fetches from.
  
<a name='GLOFC_GL4_GLVertexArray_AttributeI(int_int_int_OpenTK_Graphics_OpenGL4_VertexAttribType_int_int)_divisor'></a>
`divisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
For instancing, set to >0 for instance dividing of the data
  
  
<a name='GLOFC_GL4_GLVertexArray_Bind()'></a>
***
### GLVertexArray.Bind() Method
Bind vertex array to binding point ready for draw 
```csharp
public virtual void Bind();
```

Implements [Bind()](GLOFC.GL4.IGLVertexArray#GLOFC.GL4.IGLVertexArray.Bind() 'GLOFC.GL4.IGLVertexArray.Bind()')  
  
<a name='GLOFC_GL4_GLVertexArray_Dispose()'></a>
***
### GLVertexArray.Dispose() Method
Dispose of the vertex array 
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLVertexArray_MatrixAttribute(int_int_int)'></a>
***
### GLVertexArray.MatrixAttribute(int, int, int) Method
Set up mapping for a matrix4   
```csharp
public void MatrixAttribute(int bindingindex, int attribstart, int divisor=0);
```
##### Parameters
<a name='GLOFC_GL4_GLVertexArray_MatrixAttribute(int_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding index to map
  
<a name='GLOFC_GL4_GLVertexArray_MatrixAttribute(int_int_int)_attribstart'></a>
`attribstart` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Attribute to use in GLSL to access this data (will by +0 to +3)
  
<a name='GLOFC_GL4_GLVertexArray_MatrixAttribute(int_int_int)_divisor'></a>
`divisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
For instancing, set to >0 for instance dividing of the data
  
  
