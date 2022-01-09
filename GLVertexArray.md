The GLVertexArray holds a Vertex array object.

A vertex array object allows [[buffers|GLBuffer]] to be bound to it using the GLBuffer::Bind function, associated with a binding point.

A [[Renderable Item|GLRenderableItem]] has a vertex array object associated with it which is bound to the GL.BindVertexArray just before being drawn.

```
    [DebuggerDisplay("Id {Id}")]
    public class GLVertexArray : IGLVertexArray, IDisposable
    {
        public GLVertexArray();

        public int Id { get; }

        public void Attribute(int bindingindex, int attribindex, int components, VertexAttribType vat, int reloffset = 0, int divisor = -1);
        public void AttributeI(int bindingindex, int attribindex, int components, VertexAttribType vat, int reloffset = 0, int divisor = -1);
        public virtual void Bind();
        public virtual void Dispose();
        public void MatrixAttribute(int bindingindex, int attribstart, int divisor = 0);
    }
```