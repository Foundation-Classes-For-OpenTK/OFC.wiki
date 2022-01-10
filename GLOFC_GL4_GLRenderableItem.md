#### [GLOFC](index.md 'index')
### [GLOFC.GL4](index.md#GLOFC_GL4 'GLOFC.GL4')
## GLRenderableItem Class
Standard renderable item supporting Instancing and draw count, vertex arrays, instance data, element indexes, indirect command buffers  
It has a primitive type for Render  
It may be associated with a RenderControl state, which is to be applied before executing. If this is null, then the render state is not changed.  
It is associated with an optional VertexArray which is bound using Bind()  
It is associated with an optional InstanceData which is instanced using Bind()  
It is associated with an optional ElementBuffer giving vertex indices for all vertex inputs - this then selects the draw type to use  
It is associated with an optional IndirectBuffer giving draw command groups - this then selected the draw type to use  
It is associated with an optional ParameterBuffer (4.6) giving draw data  
Renderable items are normally put into a GLRenderProgramSortedList by shader, but can be executed directly  
using Execute.  This is normally only done for renders which do not produce output but compute to a buffer.  
Supplied a large range of static creator functions which make a renderable item out of supplied vertex data  
We can draw either arrays (A); element index (E); indirect arrays (IA); indirect element index (IE)  
type is controlled by if ElementBuffer and/or IndirectBuffer is non null  
```csharp
public class GLRenderableItem :
GLOFC.GL4.IGLRenderableItem
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderableItem  

Implements [IGLRenderableItem](GLOFC_GL4_IGLRenderableItem.md 'GLOFC.GL4.IGLRenderableItem')  
### Constructors
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.GLRenderableItem(PrimitiveType, GLRenderState, int, IGLVertexArray, IGLRenderItemData, int) Constructor
Create a renderable item.  
```csharp
public GLRenderableItem(OpenTK.Graphics.OpenGL4.PrimitiveType pt, GLOFC.GL4.GLRenderState rc, int drawcount, GLOFC.GL4.IGLVertexArray va, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
The primitive type to render
  
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_rc'></a>
`rc` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
The render state to enforce for this draw
  
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of draws
  
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_va'></a>
`va` [IGLVertexArray](GLOFC_GL4_IGLVertexArray.md 'GLOFC.GL4.IGLVertexArray')  
Vertex array to bind
  
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
Render data to bind at the draw
  
<a name='GLOFC_GL4_GLRenderableItem_GLRenderableItem(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_int_GLOFC_GL4_IGLVertexArray_GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Instance count
  
  
### Properties
<a name='GLOFC_GL4_GLRenderableItem_BaseIndexOffset'></a>
## GLRenderableItem.BaseIndexOffset Property
E: for element draws, first index element in the element index buffer to use, offset to use different groups.   
IE+IA+ICA+ICE: offset in buffer in bytes to first command entry   
```csharp
public int BaseIndexOffset { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_BaseInstance'></a>
## GLRenderableItem.BaseInstance Property
A+E: Base Instance, normally 0 (not used in indirect - this comes from the buffer) 
```csharp
public int BaseInstance { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_BaseVertex'></a>
## GLRenderableItem.BaseVertex Property
E: for element draws (but not indirect) first vertex to use in the buffer (not used in indirect - this comes from the buffer) 
```csharp
public int BaseVertex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_DrawCount'></a>
## GLRenderableItem.DrawCount Property
A+E : Draw count, IE+IA MultiDraw count, ICA+ICE Maximum draw count(don't exceed buffer size when setting this)
```csharp
public int DrawCount { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [DrawCount](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_DrawCount 'GLOFC.GL4.IGLRenderableItem.DrawCount')  
  
<a name='GLOFC_GL4_GLRenderableItem_ElementBuffer'></a>
## GLRenderableItem.ElementBuffer Property
E+IE: if non null, we doing a draw using a element buffer to control indexes
```csharp
public GLOFC.GL4.GLBuffer ElementBuffer { get; set; }
```
#### Property Value
[GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')
  
<a name='GLOFC_GL4_GLRenderableItem_ElementIndexSize'></a>
## GLRenderableItem.ElementIndexSize Property
E+IE: for element draws, its index type (byte/short/uint) 
```csharp
public OpenTK.Graphics.OpenGL4.DrawElementsType ElementIndexSize { get; set; }
```
#### Property Value
[OpenTK.Graphics.OpenGL4.DrawElementsType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.DrawElementsType 'OpenTK.Graphics.OpenGL4.DrawElementsType')
  
<a name='GLOFC_GL4_GLRenderableItem_IndirectBuffer'></a>
## GLRenderableItem.IndirectBuffer Property
IA+IE: if non null, we doing a draw using a indirect buffer to control draws 
```csharp
public GLOFC.GL4.GLBuffer IndirectBuffer { get; set; }
```
#### Property Value
[GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')
  
<a name='GLOFC_GL4_GLRenderableItem_InstanceCount'></a>
## GLRenderableItem.InstanceCount Property
A+E: Instances (not used in indirect - this comes from the buffer)
```csharp
public int InstanceCount { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [InstanceCount](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_InstanceCount 'GLOFC.GL4.IGLRenderableItem.InstanceCount')  
  
<a name='GLOFC_GL4_GLRenderableItem_MultiDrawCountStride'></a>
## GLRenderableItem.MultiDrawCountStride Property
IE+IA: distance between each command buffer entry (default is we use the maximum of elements+array structures) in bytes 
```csharp
public int MultiDrawCountStride { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_ParameterBuffer'></a>
## GLRenderableItem.ParameterBuffer Property
ICA+ICE: if non null, we doing a draw using a parameter buffer to indicate count (needs indirect buffer) 
```csharp
public GLOFC.GL4.GLBuffer ParameterBuffer { get; set; }
```
#### Property Value
[GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')
  
<a name='GLOFC_GL4_GLRenderableItem_ParameterBufferOffset'></a>
## GLRenderableItem.ParameterBufferOffset Property
ICA+ICE: Where in the parameter buffer is the control data
```csharp
public int ParameterBufferOffset { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_PrimitiveType'></a>
## GLRenderableItem.PrimitiveType Property
for Render, the primitive to issue
```csharp
public OpenTK.Graphics.OpenGL4.PrimitiveType PrimitiveType { get; set; }
```
#### Property Value
[OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')
  
<a name='GLOFC_GL4_GLRenderableItem_RenderData'></a>
## GLRenderableItem.RenderData Property
Called on bind, use to bind extra data such as textures or set up uniforms  
            may be null - no specific render data. Does not own. 
```csharp
public GLOFC.GL4.IGLRenderItemData RenderData { get; set; }
```
#### Property Value
[IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')

Implements [RenderData](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_RenderData 'GLOFC.GL4.IGLRenderableItem.RenderData')  
  
<a name='GLOFC_GL4_GLRenderableItem_RenderState'></a>
## GLRenderableItem.RenderState Property
Render State. It may be null - if so no explicit render state to apply, use current state 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
#### Property Value
[GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_RenderState 'GLOFC.GL4.IGLRenderableItem.RenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_TFObj'></a>
## GLRenderableItem.TFObj Property
TF: if set, do drawtransformfeedback.  Do not use any of the A,E,IA,IE,ICA,ICE variables 
```csharp
public GLOFC.GL4.GLTransformFeedbackObject TFObj { get; set; }
```
#### Property Value
[GLOFC.GL4.GLTransformFeedbackObject](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLTransformFeedbackObject 'GLOFC.GL4.GLTransformFeedbackObject')
  
<a name='GLOFC_GL4_GLRenderableItem_TFStream'></a>
## GLRenderableItem.TFStream Property
TFStream associated with transform feedback 
```csharp
public int TFStream { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderableItem_VertexArray'></a>
## GLRenderableItem.VertexArray Property
Vertex Array to bind. It may be null - if so no vertex data. Does not own so it needs to be added to Items list on creation 
```csharp
public GLOFC.GL4.IGLVertexArray VertexArray { get; set; }
```
#### Property Value
[IGLVertexArray](GLOFC_GL4_IGLVertexArray.md 'GLOFC.GL4.IGLVertexArray')
  
<a name='GLOFC_GL4_GLRenderableItem_Visible'></a>
## GLRenderableItem.Visible Property
Visble flag
```csharp
public bool Visible { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Visible](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_Visible 'GLOFC.GL4.IGLRenderableItem.Visible')  
  
### Methods
<a name='GLOFC_GL4_GLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
## GLRenderableItem.Bind(GLRenderState, IGLProgramShader, GLMatrixCalc) Method
Called before Render (normally by RenderList::Render) to set up data for the render.  
           currentstate may be null, meaning, don't apply  
           RenderState may be null, meaning don't change
```csharp
public void Bind(GLOFC.GL4.GLRenderState currentstate, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc matrixcalc);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_currentstate'></a>
`currentstate` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GLOFC_GL4_IGLProgramShader.md 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLOFC.GLMatrixCalc](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(GLRenderState, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderableItem.Bind(GLOFC.GL4.GLRenderState, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___int)'></a>
## GLRenderableItem.CreateElementIndex(GLBuffer, uint[], int) Method
Given a elementbuffer, fill with indexes from an array. Set ElementBuffer, ElementIndexSize, BaseIndexOffset, DrawCount 
```csharp
public void CreateElementIndex(GLOFC.GL4.GLBuffer elementbuf, uint[] eids, int base_index=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___int)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___int)_eids'></a>
`eids` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___int)_base_index'></a>
`base_index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___OpenTK_Graphics_OpenGL4_DrawElementsType_int)'></a>
## GLRenderableItem.CreateElementIndex(GLBuffer, uint[], DrawElementsType, int) Method
Given a elementbuffer, fill with indexes from an array. Drawtype sets the element index size. Set ElementBuffer, ElementIndexSize, BaseIndexOffset, DrawCount 
```csharp
public void CreateElementIndex(GLOFC.GL4.GLBuffer elementbuf, uint[] eids, OpenTK.Graphics.OpenGL4.DrawElementsType drawtype, int base_index=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___OpenTK_Graphics_OpenGL4_DrawElementsType_int)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___OpenTK_Graphics_OpenGL4_DrawElementsType_int)_eids'></a>
`eids` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___OpenTK_Graphics_OpenGL4_DrawElementsType_int)_drawtype'></a>
`drawtype` [OpenTK.Graphics.OpenGL4.DrawElementsType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.DrawElementsType 'OpenTK.Graphics.OpenGL4.DrawElementsType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndex(GLOFC_GL4_GLBuffer_uint___OpenTK_Graphics_OpenGL4_DrawElementsType_int)_base_index'></a>
`base_index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexByte(GLOFC_GL4_GLBuffer_byte___int)'></a>
## GLRenderableItem.CreateElementIndexByte(GLBuffer, byte[], int) Method
Given a elementbuffer, fill with indexes from an array. Set ElementBuffer, ElementIndexSize, BaseIndexOffset, DrawCount 
```csharp
public void CreateElementIndexByte(GLOFC.GL4.GLBuffer elementbuf, byte[] indexes, int base_index=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexByte(GLOFC_GL4_GLBuffer_byte___int)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexByte(GLOFC_GL4_GLBuffer_byte___int)_indexes'></a>
`indexes` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexByte(GLOFC_GL4_GLBuffer_byte___int)_base_index'></a>
`base_index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexUShort(GLOFC_GL4_GLBuffer_ushort___int)'></a>
## GLRenderableItem.CreateElementIndexUShort(GLBuffer, ushort[], int) Method
Given a elementbuffer, fill with indexes from an array. Set ElementBuffer, ElementIndexSize, BaseIndexOffset, DrawCount 
```csharp
public void CreateElementIndexUShort(GLOFC.GL4.GLBuffer elementbuf, ushort[] indexes, int base_index=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexUShort(GLOFC_GL4_GLBuffer_ushort___int)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexUShort(GLOFC_GL4_GLBuffer_ushort___int)_indexes'></a>
`indexes` [System.UInt16](https://docs.microsoft.com/en-us/dotnet/api/System.UInt16 'System.UInt16')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateElementIndexUShort(GLOFC_GL4_GLBuffer_ushort___int)_base_index'></a>
`base_index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.CreateFloats(GLItemsList, PrimitiveType, GLRenderState, float[], int, IGLRenderItemData, int) Method
Floats packed into buffer with configurable component number (1,2,4)  
            Attributes in 0.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateFloats(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, float[] floats, int components, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_floats'></a>
`floats` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_components'></a>
`components` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateFloats(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_float___int_GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateMatrix4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, int, int, IGLRenderItemData, int, int) Method
Matrix4 as a buffer reference.  
            Attributes in 4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateMatrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer vb, int bufoffset, int drawcount, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_vb'></a>
`vb` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_bufoffset'></a>
`bufoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateMatrix4(GLItemsList, PrimitiveType, GLRenderState, Matrix4[], int, IGLRenderItemData, int, int) Method
Matrix4.   
            Attributes in 4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateMatrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Matrix4[] matrix, int drawcount, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateMatrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Matrix4___int_GLOFC_GL4_IGLRenderItemData_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateNullVertex(PrimitiveType, GLRenderState, IGLRenderItemData, int, int) Method
Null Vertex without any data.  No data into GL pipeline.  
            Used when a uniform buffer gives info for the vertex shader to create vertices  
            Or when the vertex shader makes up its own vertexes from draw/instance counts 
```csharp
public static GLOFC.GL4.GLRenderableItem CreateNullVertex(OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.IGLRenderItemData id=null, int drawcount=1, int instancecount=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateNullVertex(OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLRenderItemData_int_int)_instancecount'></a>
`instancecount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexByte(GLOFC_GL4_GLBuffer_int_uint)'></a>
## GLRenderableItem.CreateRectangleElementIndexByte(GLBuffer, int, uint) Method
A set of rectangle indexes of reccount rectangles, with a restart after each rectangle, in Byte indexes 
```csharp
public void CreateRectangleElementIndexByte(GLOFC.GL4.GLBuffer elementbuf, int reccount, uint restartindex=255u);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexByte(GLOFC_GL4_GLBuffer_int_uint)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexByte(GLOFC_GL4_GLBuffer_int_uint)_reccount'></a>
`reccount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexByte(GLOFC_GL4_GLBuffer_int_uint)_restartindex'></a>
`restartindex` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexUShort(GLOFC_GL4_GLBuffer_int_uint)'></a>
## GLRenderableItem.CreateRectangleElementIndexUShort(GLBuffer, int, uint) Method
A set of rectangle indexes of reccount rectangles, with a restart after each rectangle, in short indexes 
```csharp
public void CreateRectangleElementIndexUShort(GLOFC.GL4.GLBuffer elementbuf, int reccount, uint restartindex=65535u);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexUShort(GLOFC_GL4_GLBuffer_int_uint)_elementbuf'></a>
`elementbuf` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexUShort(GLOFC_GL4_GLBuffer_int_uint)_reccount'></a>
`reccount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateRectangleElementIndexUShort(GLOFC_GL4_GLBuffer_int_uint)_restartindex'></a>
`restartindex` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.CreateVector3Packed2(GLItemsList, PrimitiveType, GLRenderState, Vector3[], Vector3, float, IGLRenderItemData, int) Method
Vector3 packed using GLBuffer.FillPacked2vec. Offsets and mult specify range  
            Attributes in 0.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector3Packed2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector3[] vectors, OpenTK.Vector3 offsets, float mult, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_vectors'></a>
`vectors` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_offsets'></a>
`offsets` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_mult'></a>
`mult` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector3Packed2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector3___OpenTK_Vector3_float_GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.CreateVector4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, int, int, IGLRenderItemData, int) Method
Use a buffer for Vector4 elements in attribute 0
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer vb, int drawcount, int pos=0, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_vb'></a>
`vb` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.CreateVector4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], IGLRenderItemData, int) Method
Vector4, in attribute 0
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)'></a>
## GLRenderableItem.CreateVector4Color4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Color4[], IGLRenderItemData, int) Method
Vector4, Color4, optional instance data and count  
            in attribute 0 and 1 setup vector4 and vector4 colours
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Color4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Graphics.Color4[] colours, GLOFC.GL4.IGLRenderItemData id=null, int ic=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_colours'></a>
`colours` [OpenTK.Graphics.Color4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.Color4 'OpenTK.Graphics.Color4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Color4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Graphics_Color4___GLOFC_GL4_IGLRenderItemData_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Matrix4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, GLBuffer, int, IGLRenderItemData, int, int) Method
Vector4 and Matrix4. Both are buffer references.  
            Attributes in 0,4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Matrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer shape, GLOFC.GL4.GLBuffer matrix, int drawcount, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_shape'></a>
`shape` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_matrix'></a>
`matrix` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Matrix4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], GLBuffer, IGLRenderItemData, int, int) Method
Vector4 and Matrix4. Matrix4 is a buffer reference.  
            Attributes in 0,4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Matrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, GLOFC.GL4.GLBuffer matrix, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_matrix'></a>
`matrix` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Matrix4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Matrix4[], IGLRenderItemData, int, int) Method
Vector4 and Matrix4.    
            Attributes in 0,4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Matrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Matrix4[] matrix, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector2(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, int, int, int, IGLRenderItemData, int, int) Method
Vector4 and Vector2 in one buffer, with buffer given and positions given. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer vb, int pos1, int pos2, int drawcount, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_vb'></a>
`vb` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_pos1'></a>
`pos1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_pos2'></a>
`pos2` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_int_GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector2(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector2[], IGLRenderItemData, int, int) Method
Vector4 and Vector2. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector2[] coords, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_coords'></a>
`coords` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector2(GLItemsList, PrimitiveType, GLRenderState, Tuple&lt;Vector4[],Vector2[]&gt;, IGLRenderItemData, int, int) Method
Vector4 and Vector2 in a tuple, into one buffer.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[]> vectors, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector2Indexed(GLItemsList, PrimitiveType, GLRenderState, Tuple&lt;Vector4[],Vector2[],uint[]&gt;, IGLRenderItemData, int, int) Method
Vector4 and Vector2 and index array in a tuple. Element index is created. In attributes 0,1. No primitive restart
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2Indexed(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[],uint[]> vectors, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Indexed(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2___uint____GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)'></a>
## GLRenderableItem.CreateVector4Vector2Matrix4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, GLBuffer, GLBuffer, int, IGLRenderItemData, int, int, int, int, int) Method
Vector4, Vector2 and Matrix4 in buffers.  First is model, second is coords, third is instance matrix translation  
            All are supplied by buffer references  
            Attributes in 0,1,4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2Matrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer vbuf1, GLOFC.GL4.GLBuffer vbuf2, GLOFC.GL4.GLBuffer vbuf3, int vertexcount, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int matrixdivisor=1, int buf1pos=0, int buf2pos=0, int buf3pos=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_vbuf1'></a>
`vbuf1` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_vbuf2'></a>
`vbuf2` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_vbuf3'></a>
`vbuf3` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_vertexcount'></a>
`vertexcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_buf1pos'></a>
`buf1pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_buf2pos'></a>
`buf2pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int_int_int_int)_buf3pos'></a>
`buf3pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)'></a>
## GLRenderableItem.CreateVector4Vector2Matrix4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector2[], Matrix4[], IGLRenderItemData, int, bool, int) Method
Vector4, Vector2 and Matrix4 in buffers.  First is model, second is coords, third is instance matrix translation  
            if separbuffer = true and instancematrix is null, it makes a buffer for you to fill up externally.  
            if separbuffer = true it makes as separate buffer for instancematrix  
            if separbuffer = true and instancematrix is null, you fill up the separbuffer yourself outside of this (maybe auto generated).    
            You can get this buffer using items.LastBuffer()  
            Attributes in 0,1,4-7 set up.
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2Matrix4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector2[] coords, OpenTK.Matrix4[] instancematrix, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, bool separbuf=false, int matrixdivisor=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_coords'></a>
`coords` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_instancematrix'></a>
`instancematrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_separbuf'></a>
`separbuf` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Matrix4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Matrix4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_matrixdivisor'></a>
`matrixdivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)'></a>
## GLRenderableItem.CreateVector4Vector2Vector4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector2[], Vector4[], IGLRenderItemData, int, bool, int) Method
Vector4, Vector2 and Vector4 in buffers.  First is model, second is coords, third is instance positions  
            if separbuffer = true it makes as separate buffer for instanceposition  
            if separbuffer = true and instanceposition is null, you fill up the separbuffer yourself outside of this (maybe auto generated).    
            You can get this buffer using items.LastBuffer()  
           Attributes 0,1,4 set up.  
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector2[] coords, OpenTK.Vector4[] instanceposition, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, bool separbuf=false, int divisorinstance=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_coords'></a>
`coords` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_instanceposition'></a>
`instanceposition` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_separbuf'></a>
`separbuf` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector2___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_divisorinstance'></a>
`divisorinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)'></a>
## GLRenderableItem.CreateVector4Vector2Vector4(GLItemsList, PrimitiveType, GLRenderState, Tuple&lt;Vector4[],Vector2[]&gt;, Vector4[], IGLRenderItemData, int, bool, int) Method
Vector4 and Vector2 and Vector4 in a tuple. See Vector4Vector2Vector4
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector2Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[]> pos, OpenTK.Vector4[] instanceposition, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, bool separbuf=false, int divisorinstance=1);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_pos'></a>
`pos` [System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_instanceposition'></a>
`instanceposition` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_separbuf'></a>
`separbuf` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector2Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_System_Tuple_OpenTK_Vector4___OpenTK_Vector2____OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_bool_int)_divisorinstance'></a>
`divisorinstance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, int, GLBuffer, IGLRenderItemData, int, int) Method
Two Vector4s, in buffers. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer buf1, int drawcount, GLOFC.GL4.GLBuffer buf2, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_buf1'></a>
`buf1` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_buf2'></a>
`buf2` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLBuffer_GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4(GLItemsList, PrimitiveType, GLRenderState, GLBuffer, int, int, GLBuffer, int, IGLRenderItemData, int, int) Method
Two Vector4s, both in buffers. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, GLOFC.GL4.GLBuffer buf1, int buf1off, int drawcount, GLOFC.GL4.GLBuffer buf2, int buf2off=0, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_buf1'></a>
`buf1` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_buf1off'></a>
`buf1off` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_drawcount'></a>
`drawcount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_buf2'></a>
`buf2` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_buf2off'></a>
`buf2off` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_GLOFC_GL4_GLBuffer_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], GLBuffer, int, IGLRenderItemData, int, int) Method
Two Vector4s, second in a given buffer. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, GLOFC.GL4.GLBuffer buf2, int bufoff=0, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_buf2'></a>
`buf2` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_bufoff'></a>
`bufoff` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector4[], IGLRenderItemData, int, int) Method
Two vectors4 in same buffer. Second vector can be instance divided. Drawcount set to vectors length. In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector4[] secondvector, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_secondvector'></a>
`secondvector` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4Buf2(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector4[], IGLRenderItemData, int, int) Method
Two Vector4s, in separate buffers. Second vector can be instance divided.  In attributes 0,1
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4Buf2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector4[] secondvector, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_secondvector'></a>
`secondvector` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Buf2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___GLOFC_GL4_IGLRenderItemData_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4Vector2(GLItemsList, PrimitiveType, GLRenderState, Vector4[], GLBuffer, int, Vector2[], IGLRenderItemData, int, int, int) Method
Two Vector4s, and a Vector2. Second given in buffer. First/Second in one buffer. Second and Third vector can be instance divided.  In attributes 0,1,2
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4Vector2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, GLOFC.GL4.GLBuffer secondvector, int secondoffset, OpenTK.Vector2[] thirdvector, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0, int thirddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_secondvector'></a>
`secondvector` [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_secondoffset'></a>
`secondoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_thirdvector'></a>
`thirdvector` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___GLOFC_GL4_GLBuffer_int_OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_thirddivisor'></a>
`thirddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)'></a>
## GLRenderableItem.CreateVector4Vector4Vector2(GLItemsList, PrimitiveType, GLRenderState, Vector4[], Vector4[], Vector2[], IGLRenderItemData, int, int, int) Method
Two Vector4s, and a Vector2 in one buffer. Second and Third vector can be instance divided.  In attributes 0,1,2
```csharp
public static GLOFC.GL4.GLRenderableItem CreateVector4Vector4Vector2(GLOFC.GL4.GLItemsList items, OpenTK.Graphics.OpenGL4.PrimitiveType prim, GLOFC.GL4.GLRenderState pt, OpenTK.Vector4[] vectors, OpenTK.Vector4[] secondvector, OpenTK.Vector2[] thirdvector, GLOFC.GL4.IGLRenderItemData id=null, int ic=1, int seconddivisor=0, int thirddivisor=0);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_items'></a>
`items` [GLOFC.GL4.GLItemsList](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_prim'></a>
`prim` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Graphics.OpenGL4.PrimitiveType 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_pt'></a>
`pt` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_vectors'></a>
`vectors` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_secondvector'></a>
`secondvector` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_thirdvector'></a>
`thirdvector` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_id'></a>
`id` [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_ic'></a>
`ic` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_seconddivisor'></a>
`seconddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLRenderableItem_CreateVector4Vector4Vector2(GLOFC_GL4_GLItemsList_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_GLRenderState_OpenTK_Vector4___OpenTK_Vector4___OpenTK_Vector2___GLOFC_GL4_IGLRenderItemData_int_int_int)_thirddivisor'></a>
`thirddivisor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)'></a>
## GLRenderableItem.Execute(IGLProgramShader, GLRenderState, GLMatrixCalc, GLRenderState, bool) Method
Execute a RenderableItem.   
            Use to execute outside of the normal RenderableItemList system. For a compute shader for instance.  Or for a finder.  
            appliedstate if not null overrides this.RenderState and uses that instead 
```csharp
public void Execute(GLOFC.GL4.IGLProgramShader shader, GLOFC.GL4.GLRenderState glstate, GLOFC.GLMatrixCalc c=null, GLOFC.GL4.GLRenderState appliedstate=null, bool noshaderstart=false);
```
#### Parameters
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)_shader'></a>
`shader` [IGLProgramShader](GLOFC_GL4_IGLProgramShader.md 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)_glstate'></a>
`glstate` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)_c'></a>
`c` [GLOFC.GLMatrixCalc](https://docs.microsoft.com/en-us/dotnet/api/GLOFC.GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)_appliedstate'></a>
`appliedstate` [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderableItem_Execute(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_GLOFC_GL4_GLRenderState_bool)_noshaderstart'></a>
`noshaderstart` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_GLRenderableItem_Render()'></a>
## GLRenderableItem.Render() Method
Render - submit a draw to GL with the render data provided.  Parameters select the draw type submitted.  
            Bind must have been called first.  
            The shader must already be set up - RenderableLists sets the shader up before calling this
```csharp
public void Render();
```

Implements [Render()](GLOFC_GL4_IGLRenderableItem.md#GLOFC_GL4_IGLRenderableItem_Render() 'GLOFC.GL4.IGLRenderableItem.Render()')  
  
