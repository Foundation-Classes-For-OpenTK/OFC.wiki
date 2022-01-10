#### [GLOFC](index.md 'index')
### Namespaces
<a name='GLOFC'></a>
## GLOFC Namespace

| Classes | |
| :--- | :--- |
| [GLStatics](GLOFC_GLStatics.md 'GLOFC.GLStatics') | GL Statics functions are generic to GL as a whole (not specifically for GL4).  Most of these are used by the render state so you don't have to control them manually.<br/>Extensions and HasExtensions is useful to know if your GL has a specific GL extension.<br/>Check is used to verify GL is happy and can be sprinkled around your code to make sure nothing is wrong.<br/> |
| [GLStaticsMatrix4](GLOFC_GLStaticsMatrix4.md 'GLOFC.GLStaticsMatrix4') |  |
| [ObjectExtensionsColors](GLOFC_ObjectExtensionsColors.md 'GLOFC.ObjectExtensionsColors') | Static extensions for helping with Color<br/> |
  
<a name='GLOFC_GL4'></a>
## GLOFC.GL4 Namespace

| Classes | |
| :--- | :--- |
| [GL4Statics](GLOFC_GL4_GL4Statics.md 'GLOFC.GL4.GL4Statics') | GL4 Statics functions are specific functions for GL4.  Some of these are used by the render state so you don't have to control them manually.<br/> |
| [GLBuffer](GLOFC_GL4_GLBuffer.md 'GLOFC.GL4.GLBuffer') | Local data block, writable in Vectors etc, supports std140 and std430<br/>            you can use Allocate then Fill direct<br/>            or you can use the GL Mapping function which maps the buffer into memory  |
| [GLFrameBuffer](GLOFC_GL4_GLFrameBuffer.md 'GLOFC.GL4.GLFrameBuffer') | Frame Buffer object, for drawing into  |
| [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards.md 'GLOFC.GL4.GLLayoutStandards') | implements open GL standards on writing data to a GLBuffer.<br/> |
| [GLMemoryBarrier](GLOFC_GL4_GLMemoryBarrier.md 'GLOFC.GL4.GLMemoryBarrier') | This class wraps GL memory barriers<br/> |
| [GLProgram](GLOFC_GL4_GLProgram.md 'GLOFC.GL4.GLProgram') | This is the base for all programs<br/>             programs hold GLShaders which are compiled and linked into the Program<br/>             Once linked, the program can execute the shaders<br/>             it holds one or more GLShaders (Vertex/ Geo/ Fragment etc)  |
| [GLRenderableItem](GLOFC_GL4_GLRenderableItem.md 'GLOFC.GL4.GLRenderableItem') | Standard renderable item supporting Instancing and draw count, vertex arrays, instance data, element indexes, indirect command buffers<br/>It has a primitive type for Render<br/>It may be associated with a RenderControl state, which is to be applied before executing. If this is null, then the render state is not changed.<br/>It is associated with an optional VertexArray which is bound using Bind()<br/>It is associated with an optional InstanceData which is instanced using Bind()<br/>It is associated with an optional ElementBuffer giving vertex indices for all vertex inputs - this then selects the draw type to use<br/>It is associated with an optional IndirectBuffer giving draw command groups - this then selected the draw type to use<br/>It is associated with an optional ParameterBuffer (4.6) giving draw data<br/>Renderable items are normally put into a GLRenderProgramSortedList by shader, but can be executed directly<br/>using Execute.  This is normally only done for renders which do not produce output but compute to a buffer.<br/>Supplied a large range of static creator functions which make a renderable item out of supplied vertex data<br/>We can draw either arrays (A); element index (E); indirect arrays (IA); indirect element index (IE)<br/>type is controlled by if ElementBuffer and/or IndirectBuffer is non null<br/> |
| [GLRenderBuffer](GLOFC_GL4_GLRenderBuffer.md 'GLOFC.GL4.GLRenderBuffer') | A render buffer can be used as a target for GLFrameBuffer instead of a texture |
| [GLRenderState](GLOFC_GL4_GLRenderState.md 'GLOFC.GL4.GLRenderState') | Wraps the openGL main state variables in a class so they get selected correctly for each render.<br/>             An instance of this class is associated with each GLRenderableItem<br/>             |

| Interfaces | |
| :--- | :--- |
| [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader.md 'GLOFC.GL4.IGLPipelineComponentShader') | Pipleine Component Shader Interface. All pipeline components must come from this   |
| [IGLProgramShader](GLOFC_GL4_IGLProgramShader.md 'GLOFC.GL4.IGLProgramShader') | Program Shader Interface  |
| [IGLRenderableItem](GLOFC_GL4_IGLRenderableItem.md 'GLOFC.GL4.IGLRenderableItem') | Renderable item interface |
| [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData.md 'GLOFC.GL4.IGLRenderItemData') | Renderable item data, called at binding point |
| [IGLShader](GLOFC_GL4_IGLShader.md 'GLOFC.GL4.IGLShader') | Shader Interface. All shaders inherit from this  |
| [IGLTexture](GLOFC_GL4_IGLTexture.md 'GLOFC.GL4.IGLTexture') | Texture interface  |
| [IGLVertexArray](GLOFC_GL4_IGLVertexArray.md 'GLOFC.GL4.IGLVertexArray') | Vertex Array Interface. To be attached to a renderableitem, vertex arrays need to be based on this  |

| Enums | |
| :--- | :--- |
| [GLRenderState.ColorMask](GLOFC_GL4_GLRenderState_ColorMask.md 'GLOFC.GL4.GLRenderState.ColorMask') | Colour Mask flags  |
  
