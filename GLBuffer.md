The [GLBuffer](../blob/master/OFC/GL4/BasicTypes/GLBuffer.cs) provides a wrapper around a GL Buffer.

Your can create, allocate, dispose, resize the buffer.

Multiple Fill (prefixed by an Allocate) or AllocateFill functions allow you to transfer data to the buffer.

Vector2,4's, floats, ints, Matrix4's can be filled or read/written from the buffer.

Write functions (prefixed by an Allocate, then a StartWrite) allow you to write mix of data.

Read functions (prefixed by a StartRead) allow individual read access to parts of the buffer.

You must use StopReadWrite after a StartRead/StartWrite.

Binding functions are provided to bind the buffer to various GL binding points, such as element buffers, indirect buffers, parameter buffers, vertex arrays, etc.


```
    [DebuggerDisplay("Id {Id} Length {Length}")]
    public class GLBuffer : GLLayoutStandards, IDisposable
    {
        public const int WriteIndirectArrayStride = 16;
        public const int WriteIndirectElementsStride = 16;

        public GLBuffer(bool std430 = false);
        public GLBuffer(int allocatesize, bool std430 = false, BufferUsageHint bh = BufferUsageHint.StaticDraw);

        public int Id { get; }

        public static void UnbindQuery();
        public static void UnbindTransformFeedback(int index, int xfb = 0);
        public void AlignFloat();
        public void AlignMat4();
        public void AlignVec4();
        public void AllocateBytes(int bytessize, BufferUsageHint uh = BufferUsageHint.StaticDraw);
        public void AllocateFill(Matrix4[] mats);
        public void AllocateFill(byte[] data);
        public void AllocateFill(Vector4[] vertices, Vector2[] tex);
        public void AllocateFill(Vector4[] vertices);
        public void AllocateFill(Vector2[] vertices);
        public void AllocateFill(uint[] data);
        public void AllocateFill(float[] vertices);
        public void AllocateFill(ushort[] words);
        public void AllocateStartWrite(int datasize);
        public void Bind(GLVertexArray va, int bindingindex, int start, int stride, int divisor = 0);
        public void Bind(int bindingindex, BufferRangeTarget tgr);
        public void BindElement();
        public void BindIndirect();
        public void BindParameter();
        public void BindQuery();
        public void BindTransformFeedback(int index, int xfb = 0, int offset = 0, int size = -1);
        public void CopyTo(GLBuffer other, int pos, int otherpos, int length, BufferUsageHint uh = BufferUsageHint.StaticDraw);
        public void Dispose();
        public void Fill(ushort[] words, int length = -1);
        public void Fill(byte[] data, int length = -1);
        public void Fill(Matrix4[] mats, int sourceoffset, int sourcelength);
        public void Fill(Matrix4[] mats, int length = -1);
        public void Fill(Vector4[] vertices, int sourceoffset, int sourcelength);
        public void Fill(Vector4[] vertices, int length = -1);
        public void Fill(Vector2[] vertices, int length = -1);
        public void Fill(GLMatrixArray a);
        public void Fill(float[] floats, int length = -1);
        public void Fill(uint[] data, int length = -1);
        public void Fill(Color4[] colours, int length = -1);
        public void FillPacked2vec(Vector3[] vertices, Vector3 offsets, float mult);
        public void FillRectangularIndicesBytes(int reccount, uint restartindex = 255);
        public void FillRectangularIndicesShort(int reccount, uint restartindex = 65535);
        public byte[] ReadBuffer(int offset, int len);
        public byte[] ReadBytes(int size);
        public float ReadFloat();
        public float[] ReadFloats(int count, bool ignorestd130 = false);
        public float[] ReadFloats(int offset, int number, bool ignorestd130 = false);
        public int ReadInt();
        public int ReadInt(int offset);
        public int[] ReadInts(int count, bool ignorestd130 = false);
        public int[] ReadInts(int offset, int number, bool ignorestd130 = false);
        public long ReadLong();
        public long[] ReadLongs(int count, bool ignorestd130 = false);
        public long[] ReadLongs(int offset, int number, bool ignorestd130 = false);
        public Matrix4 ReadMatrix4();
        public Matrix4[] ReadMatrix4s(int count);
        public Matrix4[] ReadMatrix4s(int offset, int number);
        public Vector2[] ReadVector2s(int count);
        public Vector2[] ReadVector2s(int offset, int number);
        public Vector3[] ReadVector3s(int offset, int number);
        public Vector3[] ReadVector3s(int count);
        public Vector3[] ReadVector3sPacked(int offset, int number);
        public Vector3[] ReadVector3sPacked(int count);
        public Vector4 ReadVector4();
        public Vector4[] ReadVector4s(int offset, int number);
        public Vector4[] ReadVector4s(int count);
        public void ResetFillPos(int pos = 0);
        public void Resize(int newlength, BufferUsageHint uh = BufferUsageHint.StaticDraw);
        public void Skip(int p);
        public void StartRead(int fillpos, int datasize = 0);
        public void StartWrite(int fillpos, int datasize = 0, BufferAccessMask bam = BufferAccessMask.MapInvalidateRangeBit);
        public void StopReadWrite();
        public void Write(int v);
        public void Write(int offset, float[] a);
        public void Write(Matrix4 mat, int repeat = 1);
        public void Write(Vector4 v4, int repeat = 1);
        public void Write(Rectangle r);
        public void Write(Vector3 mat, float vec4other);
        public void Write(float v);
        public void Write(float[] a, int length = -1);
        public void Write(float[] a, int length, int sourceoffset = 0);
        public void Write(short v);
        public void Write(short[] a, int length = -1);
        public void Write(long v);
        public void Write(long[] a, int length = -1);
        public void Write(byte v);
        public void Write(byte[] a, int length = -1);
        public void Write(int[] a, int length = -1);
        public void WriteCont(float[] a, int length = -1);
        public void WriteIndirectArray(int vertexcount, int instancecount = 1, int firstvertex = 0, int baseinstance = 0);
        public void WriteIndirectElements(int vertexcount, int instancecount = 1, int firstindex = 0, int basevertex = 0, int baseinstance = 0);
        public void Zero(int pos, int length);
        public void ZeroBuffer();
```
