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






