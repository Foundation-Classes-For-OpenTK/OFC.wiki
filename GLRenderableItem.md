You construct a render item using [GLRenderableItem](../blob/master/OFC/GL4/Renderers/RenderableItem.cs) class.

This defines the 

* [[PrimitiveType|Primitive Type]]
* [[RenderState|GLRenderState]]
* [[VertexArray|GLVertexArray]] (may be null)
* DrawCount

At a minimum.  This defines a GL draw.

You can also set extended attributes, like:

* Instance Count
* Base Instance
* ElementBuffer
* IndirectBuffer
* ParameterBuffer
* ElementIndexSize
* ParameterBufferOffset
* BaseIndexOffset
* BaseVertex
* MultiDrawCountStride
* TFObj  (Transform feedback)
* TFStream

These allow you do define parameters for extended draws, like index element draws, parameter draws etc.

The class [[IGLRenderData|IGLRenderData]] allows you to attach a callback class to be called during the bind, allowing you to set up uniforms etc.

The class executes provides Bind() and Render() functions to execute the draw.

There are a large number of static factory functions to make a GLRenderableItem. These take data, set up a vertex buffer, and return a renderable item. An example is:

public static GLRenderableItem CreateVector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, 
                                        IGLRenderItemData id = null, int ic = 1)

Which takes a vector 4, stores it in a [[GLBuffer|GLBuffer]], and returns a renderable item.

GLRenderableItems are usually stored in the [[GLRenderProgramSortedList|GLRenderProgramSortedList]] for execution.  If you want to execute them individually, an Execute function is provided. 


```
    [DebuggerDisplay("RI {PrimitiveType} d{DrawCount} i{InstanceCount}")]
    public class GLRenderableItem : IGLRenderableItem
    {
        public GLRenderableItem(PrimitiveType pt, GLRenderState rc, int drawcount, IGLVertexArray va, IGLRenderItemData id = null, int ic = 1);

        public PrimitiveType PrimitiveType { get; set; }
        public GLRenderState RenderState { get; set; }
        public IGLVertexArray VertexArray { get; set; }
        public int DrawCount { get; set; }
        public int InstanceCount { get; set; }
        public int BaseInstance { get; set; }
        public GLBuffer ElementBuffer { get; set; }
        public GLBuffer IndirectBuffer { get; set; }
        public GLBuffer ParameterBuffer { get; set; }
        public DrawElementsType ElementIndexSize { get; set; }
        public int ParameterBufferOffset { get; set; }
        public int BaseIndexOffset { get; set; }
        public int BaseVertex { get; set; }
        public int MultiDrawCountStride { get; set; }
        public IGLRenderItemData RenderData { get; set; }
        public bool Visible { get; set; }
        public GLTransformFeedbackObject TFObj { get; set; }
        public int TFStream { get; set; }

        public static GLRenderableItem CreateFloats(GLItemsList items, PrimitiveType prim, GLRenderState pt, float[] floats, int components, IGLRenderItemData id = null, int ic = 1);
        public static GLRenderableItem CreateMatrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Matrix4[] matrix, int drawcount, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1);
        public static GLRenderableItem CreateMatrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer vb, int bufoffset, int drawcount, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1);
        public static GLRenderableItem CreateNullVertex(PrimitiveType prim, GLRenderState pt, IGLRenderItemData id = null, int drawcount = 1, int instancecount = 1);
        public static GLRenderableItem CreateVector3Packed2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector3[] vectors, Vector3 offsets, float mult, IGLRenderItemData id = null, int ic = 1);
        public static GLRenderableItem CreateVector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, IGLRenderItemData id = null, int ic = 1);
        public static GLRenderableItem CreateVector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer vb, int drawcount, int pos = 0, IGLRenderItemData id = null, int ic = 1);
        public static GLRenderableItem CreateVector4Color4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Color4[] colours, IGLRenderItemData id = null, int ic = 1);
        public static GLRenderableItem CreateVector4Matrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Matrix4[] matrix, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1);
        public static GLRenderableItem CreateVector4Matrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, GLBuffer matrix, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1);
        public static GLRenderableItem CreateVector4Matrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer shape, GLBuffer matrix, int drawcount, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1);
        public static GLRenderableItem CreateVector4Vector2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector2[] coords, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector2(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer vb, int pos1, int pos2, int drawcount, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Tuple<Vector4[], Vector2[]> vectors, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector2Indexed(GLItemsList items, PrimitiveType prim, GLRenderState pt, Tuple<Vector4[], Vector2[], uint[]> vectors, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector2Matrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector2[] coords, Matrix4[] instancematrix, IGLRenderItemData id = null, int ic = 1, bool separbuf = false, int matrixdivisor = 1);
        public static GLRenderableItem CreateVector4Vector2Matrix4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer vbuf1, GLBuffer vbuf2, GLBuffer vbuf3, int vertexcount, IGLRenderItemData id = null, int ic = 1, int matrixdivisor = 1, int buf1pos = 0, int buf2pos = 0, int buf3pos = 0);
        public static GLRenderableItem CreateVector4Vector2Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector2[] coords, Vector4[] instanceposition, IGLRenderItemData id = null, int ic = 1, bool separbuf = false, int divisorinstance = 1);
        public static GLRenderableItem CreateVector4Vector2Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Tuple<Vector4[], Vector2[]> pos, Vector4[] instanceposition, IGLRenderItemData id = null, int ic = 1, bool separbuf = false, int divisorinstance = 1);
        public static GLRenderableItem CreateVector4Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector4[] secondvector, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer buf1, int drawcount, GLBuffer buf2, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, GLBuffer buf1, int buf1off, int drawcount, GLBuffer buf2, int buf2off = 0, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, GLBuffer buf2, int bufoff = 0, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4Buf2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector4[] secondvector, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4Vector2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, Vector4[] secondvector, Vector2[] thirdvector, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0, int thirddivisor = 0);
        public static GLRenderableItem CreateVector4Vector4Vector2(GLItemsList items, PrimitiveType prim, GLRenderState pt, Vector4[] vectors, GLBuffer secondvector, int secondoffset, Vector2[] thirdvector, IGLRenderItemData id = null, int ic = 1, int seconddivisor = 0, int thirddivisor = 0);
        public void Bind(GLRenderState currentstate, IGLProgramShader shader, GLMatrixCalc c);
        public void CreateElementIndex(GLBuffer elementbuf, uint[] eids, int base_index = 0);
        public void CreateElementIndex(GLBuffer elementbuf, uint[] eids, DrawElementsType drawtype, int base_index = 0);
        public void CreateElementIndexByte(GLBuffer elementbuf, byte[] indexes, int base_index = 0);
        public void CreateElementIndexUShort(GLBuffer elementbuf, ushort[] indexes, int base_index = 0);
        public void CreateRectangleElementIndexByte(GLBuffer elementbuf, int reccount, uint restartindex = 255);
        public void CreateRectangleElementIndexUShort(GLBuffer elementbuf, int reccount, uint restartindex = 65535);
        public void Execute(IGLProgramShader shader, GLRenderState glstate, GLMatrixCalc c = null, GLRenderState appliedstate = null, bool noshaderstart = false);
        public void Render();
```



