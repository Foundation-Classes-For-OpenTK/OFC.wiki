#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### Namespaces
<a name='GLOFC'></a>
## GLOFC Namespace
This namespace contains the base GL classes   
* The MatrixCalc, which can transform eye and lookat positions into projection and model transforms, and can handle screen co-ordinated, viewports.  
* Classes to handle mouse and keyboard events  
* Static classes to assist in using GL items such as vectors and matrices  
* Static classes to wrap GL functions in more friendly wrappers  

| Classes | |
| :--- | :--- |
| [GLHandledArgs](GLOFC_GLHandledArgs 'GLOFC.GLHandledArgs') | Handled args<br/> |
| [GLKeyEventArgs](GLOFC_GLKeyEventArgs 'GLOFC.GLKeyEventArgs') | Key arguments<br/> |
| [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc') | This class holds and computes the model and projection matrices, and the screen co-ord matrix<br/> |
| [GLMesh](GLOFC_GLMesh 'GLOFC.GLMesh') | Class holds a Mesh, consisting of vertices and indices<br/> |
| [GLMeshIndices](GLOFC_GLMeshIndices 'GLOFC.GLMeshIndices') | Class holds a list of Mesh Indices for Vertex, Textures and Normals<br/> |
| [GLMeshVertices](GLOFC_GLMeshVertices 'GLOFC.GLMeshVertices') | Class holds a mesh consisting of vertices, texture vertices, Normals<br/> |
| [GLMouseEventArgs](GLOFC_GLMouseEventArgs 'GLOFC.GLMouseEventArgs') | Mouse Event Args to program<br/> |
| [GLStatics](GLOFC_GLStatics 'GLOFC.GLStatics') | GL Statics functions are generic to GL as a whole (not specifically for GL4).  Most of these are used by the render state so you don't have to control them manually.<br/>Extensions and HasExtensions is useful to know if your GL has a specific GL extension.<br/>Check is used to verify GL is happy and can be sprinkled around your code to make sure nothing is wrong.<br/> |
| [GLStaticsMatrix4](GLOFC_GLStaticsMatrix4 'GLOFC.GLStaticsMatrix4') | Matrix 4 helpers<br/> |
| [GLStaticsVector2](GLOFC_GLStaticsVector2 'GLOFC.GLStaticsVector2') | Static helper functions for Vector2<br/> |
| [GLStaticsVector3](GLOFC_GLStaticsVector3 'GLOFC.GLStaticsVector3') | Static helper functions for Vector3<br/> |
| [GLStaticsVector4](GLOFC_GLStaticsVector4 'GLOFC.GLStaticsVector4') | Static helper functions for Vector4<br/> |

| Interfaces | |
| :--- | :--- |
| [GLWindowControl](GLOFC_GLWindowControl 'GLOFC.GLWindowControl') | This is the base interface which feed thru events from the window driving to consumers<br/>GLWinFormControl is based on it, and uses OpenTk.GLControl as the winforms control to receive all key/mouse events from<br/>GLControlDisplay is a class based on it so that it can dispatch events in the same way<br/> |
  
<a name='GLOFC_Controller'></a>
## GLOFC.Controller Namespace
This namespace contains the controller 3D classes which allow the lookat and eyeposition to be manipulated efficiently by keyboard and mouse  
* Controller3D (and the double version) are the top level 3D controller class and handles keyboard and mouse interactions  
* Controller3DBase is common between the float and double versions of the controller.  
* KeyboardMonitor remembers key presses.  
* PositionCamera (and the double version) holds the lookat position, camera position and camera direction, the zoom, and has slew functions to move around the world space  

| Classes | |
| :--- | :--- |
| [Controller3D](GLOFC_Controller_Controller3D 'GLOFC.Controller.Controller3D') | Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.<br/>Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield <br/>Attaches to a GLWindowControl and hooks its events to provide control <br/> |
| [Controller3DBase](GLOFC_Controller_Controller3DBase 'GLOFC.Controller.Controller3DBase') | Base class for 3dControllers - handles mouse and keyboard <br/> |
| [Controller3Dd](GLOFC_Controller_Controller3Dd 'GLOFC.Controller.Controller3Dd') | Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.<br/>Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield <br/>Attaches to a GLWindowControl and hooks its events to provide control <br/> |
| [KeyboardMonitor](GLOFC_Controller_KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor') | Keyboard monitor - used to track keypresses<br/> |
| [PositionCamera](GLOFC_Controller_PositionCamera 'GLOFC.Controller.PositionCamera') | Holds position (lookat, eye) and camera direction<br/> |
| [PositionCamerad](GLOFC_Controller_PositionCamerad 'GLOFC.Controller.PositionCamerad') | Holds position (lookat, eye) and camera direction<br/> |
  
<a name='GLOFC_GL4'></a>
## GLOFC.GL4 Namespace
This namespace contains the base GL4 classes which wrap the open GL elements.  

| Classes | |
| :--- | :--- |
| [GL4Statics](GLOFC_GL4_GL4Statics 'GLOFC.GL4.GL4Statics') | GL4 Statics functions are specific functions for GL4.  Some of these are used by the render state so you don't have to control them manually.<br/> |
| [GLAtomicBlock](GLOFC_GL4_GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock') | Atomic counter blocks. Blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') | Local data block, writable in Vectors etc, supports std140 and std430<br/>            you can use Allocate then Fill direct<br/>            or you can use the GL Mapping function which maps the buffer into memory  |
| [GLComputeShaderList](GLOFC_GL4_GLComputeShaderList 'GLOFC.GL4.GLComputeShaderList') | A compute shader list. Use Run() to execute all compute shaders |
| [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') | GLDataBlock extends a GLBuffer and allows it to bind to a binding index <br/> |
| [GLFenceSync](GLOFC_GL4_GLFenceSync 'GLOFC.GL4.GLFenceSync') | Fence Functions<br/> |
| [GLFrameBuffer](GLOFC_GL4_GLFrameBuffer 'GLOFC.GL4.GLFrameBuffer') | Frame Buffer object, for drawing into  |
| [GLItemsList](GLOFC_GL4_GLItemsList 'GLOFC.GL4.GLItemsList') | This is a memory class in which you can register GL type items and it will manage them <br/>Items have names to find them again<br/> |
| [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') | implements open GL standards on writing data to a GLBuffer.<br/>std140 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N. <br/>.. array alignment is vec4 for all, stride vec4.  <br/>.. mat4 alignment is vec4<br/>std430 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N. <br/>.. array alignment is same as scalar, stride is as per scalar<br/> |
| [GLMatrixCalcUniformBlock](GLOFC_GL4_GLMatrixCalcUniformBlock 'GLOFC.GL4.GLMatrixCalcUniformBlock') | Matrix uniform block stored into uniform buffer 0 (fixed). The uniform block is formatted as follows:<br/>layout(std140, binding=0) uniform MatrixCalc<br/>{<br/>mat4 ProjectionModelMatrix;<br/>mat4 ProjectionMatrix;<br/>mat4 ModelMatrix;<br/>vec4 TargetPosition;		// vertex position, before ModelMatrix<br/>vec4 EyePosition;			// vertex position, before ModelMatrix<br/>float EyeDistance;          // between eye and target<br/>mat4 ScreenMatrix;			// for co-ordinate transforms between screen coords and display coords<br/>} mc;<br/> |
| [GLMemoryBarrier](GLOFC_GL4_GLMemoryBarrier 'GLOFC.GL4.GLMemoryBarrier') | This class wraps GL memory barriers<br/> |
| [GLProgram](GLOFC_GL4_GLProgram 'GLOFC.GL4.GLProgram') | This is the base for all programs<br/>             programs hold GLShaders which are compiled and linked into the Program<br/>             Once linked, the program can execute the shaders<br/>             it holds one or more GLShaders (Vertex/ Geo/ Fragment etc)  |
| [GLRenderableItem](GLOFC_GL4_GLRenderableItem 'GLOFC.GL4.GLRenderableItem') | Standard renderable item supporting Instancing and draw count, vertex arrays, instance data, element indexes, indirect command buffers<br/>It has a primitive type for Render<br/>It may be associated with a RenderControl state, which is to be applied before executing. If this is null, then the render state is not changed.<br/>It is associated with an optional VertexArray which is bound using Bind()<br/>It is associated with an optional InstanceData which is instanced using Bind()<br/>It is associated with an optional ElementBuffer giving vertex indices for all vertex inputs - this then selects the draw type to use<br/>It is associated with an optional IndirectBuffer giving draw command groups - this then selected the draw type to use<br/>It is associated with an optional ParameterBuffer (4.6) giving draw data<br/>Renderable items are normally put into a GLRenderProgramSortedList by shader, but can be executed directly<br/>using Execute.  This is normally only done for renders which do not produce output but compute to a buffer.<br/>Supplied a large range of static creator functions which make a renderable item out of supplied vertex data<br/>We can draw either arrays (A); element index (E); indirect arrays (IA); indirect element index (IE)<br/>type is controlled by if ElementBuffer and/or IndirectBuffer is non null<br/> |
| [GLRenderBuffer](GLOFC_GL4_GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer') | A render buffer can be used as a target for GLFrameBuffer instead of a texture |
| [GLRenderDataColor](GLOFC_GL4_GLRenderDataColor 'GLOFC.GL4.GLRenderDataColor') | Bind color data<br/> |
| [GLRenderDataTexture](GLOFC_GL4_GLRenderDataTexture 'GLOFC.GL4.GLRenderDataTexture') | Texture only bind<br/> |
| [GLRenderDataTranslationRotation](GLOFC_GL4_GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation') | Called per object, by the RenderableItem, to bind any data needed to place/rotate the object etc<br/>Translation,scaling and rotation of object, placed at 0,0,0, to position.<br/>optional Lookat to look at viewer<br/>optional texture bind<br/> |
| [GLRenderDataTranslationRotationColor](GLOFC_GL4_GLRenderDataTranslationRotationColor 'GLOFC.GL4.GLRenderDataTranslationRotationColor') | Rotation, Position, Scale plus Color data in ColorBind. Expands on GLRenderDataTranslationRotation<br/> |
| [GLRenderDataTranslationRotationTexture](GLOFC_GL4_GLRenderDataTranslationRotationTexture 'GLOFC.GL4.GLRenderDataTranslationRotationTexture') | Rotation/translation scale with texture bind. Expands on GLRenderDataTranslationRotation<br/> |
| [GLRenderDataWorldPositionColor](GLOFC_GL4_GLRenderDataWorldPositionColor 'GLOFC.GL4.GLRenderDataWorldPositionColor') | World Position and Color Index bind into one Vector4<br/> |
| [GLRenderProgramSortedList](GLOFC_GL4_GLRenderProgramSortedList 'GLOFC.GL4.GLRenderProgramSortedList') | This is a render list, holding a list of Shader programs<br/>Each shader program is associated with zero or more RenderableItems <br/>The shader calls Start() for each shader, then goes thru the render list (if it has one) , setting up the render control, then Binding and Rendering each item<br/>then it calls Finish() on the shader and moves onto the next one.<br/>Shaders are executed in the order added, and all renderable items below them are executed in order added to that shader (unless overriden by atend flag)<br/>You can decide to force the normal renderable items to be added to the end of the list (creating a duplicate shader at the end if required) instead of the first instance of the shader<br/>Compute shaders are always added onto the end the end of the shader list<br/>Operations added in a shader slot are always added onto the end the end of the shader list<br/>You can add an operation to the render list of a shader as well.<br/> |
| [GLRenderState](GLOFC_GL4_GLRenderState 'GLOFC.GL4.GLRenderState') | Wraps the openGL main state variables in a class so they get selected correctly for each render.<br/>             An instance of this class is associated with each GLRenderableItem<br/>             |
| [GLScissors](GLOFC_GL4_GLScissors 'GLOFC.GL4.GLScissors') | Scissor control - use manually between render lists or use via operations<br/> |
| [GLShader](GLOFC_GL4_GLShader 'GLOFC.GL4.GLShader') | This is a GL shader object of type ShaderType.<br/> |
| [GLStencil](GLOFC_GL4_GLStencil 'GLOFC.GL4.GLStencil') | Stencil Control functions, for use manually or via Operations<br/>To draw, the stuff you want to keep use SetStencil() which fills up those pixels with 1 <br/>To mask the rest, use OnlyIfEqual(0) which will allow painting only if stencil pixels are 0 (the default)<br/>To only draw in the stencil area, use OnlyIfEqual(1)<br/> |
| [GLStorageBlock](GLOFC_GL4_GLStorageBlock 'GLOFC.GL4.GLStorageBlock') | Storage blocks - std140 and 430. Writable. Can perform Atomics.  Storage blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLTransformFeedback](GLOFC_GL4_GLTransformFeedback 'GLOFC.GL4.GLTransformFeedback') | Holds a transform feedback object and has statics for general TF operations<br/> |
| [GLUniformBlock](GLOFC_GL4_GLUniformBlock 'GLOFC.GL4.GLUniformBlock') | Uniform blocks - std140 only.  Blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLVertexArray](GLOFC_GL4_GLVertexArray 'GLOFC.GL4.GLVertexArray') | Vertex Array indicate binding of buffers to draws. Mapping is usually dealt with by GLRenderableItem static setup functions.<br/> |
| [GLVolumetricUniformBlock](GLOFC_GL4_GLVolumetricUniformBlock 'GLOFC.GL4.GLVolumetricUniformBlock') | Uniform block to store volumetric control information into<br/> |

| Interfaces | |
| :--- | :--- |
| [IGLPipelineComponentShader](GLOFC_GL4_IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader') | Pipleine Component Shader Interface. All pipeline components must come from this   |
| [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader') | Program Shader Interface  |
| [IGLRenderableItem](GLOFC_GL4_IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem') | Renderable item interface |
| [IGLRenderItemData](GLOFC_GL4_IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData') | Renderable item data, called at binding point |
| [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader') | Shader Interface. All shaders inherit from this  |
| [IGLTexture](GLOFC_GL4_IGLTexture 'GLOFC.GL4.IGLTexture') | Texture interface  |
| [IGLVertexArray](GLOFC_GL4_IGLVertexArray 'GLOFC.GL4.IGLVertexArray') | Vertex Array Interface. To be attached to a renderableitem, vertex arrays need to be based on this  |
  
<a name='GLOFC_GL4_Bitmaps'></a>
## GLOFC.GL4.Bitmaps Namespace
This namespace contains classes which help throw multiple bitmaps efficently onto the screen, and manage their lifecycles  

| Classes | |
| :--- | :--- |
| [GLBitmaps](GLOFC_GL4_Bitmaps_GLBitmaps 'GLOFC.GL4.Bitmaps.GLBitmaps') | Class can hold varying number of bitmaps, all of the same size, each can be rotated/sized/lookat individually.<br/>can be alpha blended either by distance in or out. See GLPLVertexShaderQuadTextureWithMatrixTranslation<br/>You can delete by tag name or clear all<br/>you can add/remove by generation<br/>Holds as many text bitmaps as you need, it will grow to fit. It won't shrink, but it will reuse deleted slot.<br/> |
  
<a name='GLOFC_GL4_Buffers'></a>
## GLOFC.GL4.Buffers Namespace
This namespace contains various complex buffer objects which allow the GL buffers to the manipulated efficiently.  

| Classes | |
| :--- | :--- |
| [GLMatrixBufferWithGenerations](GLOFC_GL4_Buffers_GLMatrixBufferWithGenerations 'GLOFC.GL4.Buffers.GLMatrixBufferWithGenerations') | Class holds a Buffer, filled with Matrices. Used normally by GLPLVertexShaderQuadTextureWithMatrixTranslation<br/>[0,3] = image index, [1,3] = ctrl word ( less than 0 not shown, 0++ ctrl as per GLPL)<br/>You can delete by tag name or clear all<br/>You can delete by generation<br/> |
| [GLObjectsWithLabels](GLOFC_GL4_Buffers_GLObjectsWithLabels 'GLOFC.GL4.Buffers.GLObjectsWithLabels') | Class holds a set of objects, with labels underneath them<br/>It uses a GLVertexBufferIndirect to hold a vertex buffer and indirect commands, with multiple textures supplied to the shader<br/>The object drawn is defined by its objectshader, and its model vertices are in objectbuffer (start of) of objectlength<br/>Object shader will get vertex attribute 0 = objectbuffer vector4s, and vertex 1 = worldpositions of items added (instance divided)<br/>use with text shader GLShaderPipeline(new GLPLVertexShaderQuadTextureWithMatrixTranslation(), new GLPLFragmentShaderTexture2DIndexedMulti(0,0,true, texunitspergroup));<br/>multiple textures can be bound to carry the text labels, the number given by textures, limited by opengl texture limit per fragment shader(GetMaxTextureDepth())<br/>that gives the number of objects that can be produced <br/> |
| [GLSetOfMatrixBufferWithGenerations](GLOFC_GL4_Buffers_GLSetOfMatrixBufferWithGenerations 'GLOFC.GL4.Buffers.GLSetOfMatrixBufferWithGenerations') | Class holds a set of GLMatrixBufferWithGenerations <br/>You can delete by tag name or clear all<br/>You can delete by generation<br/> |
| [GLSetOfObjectsWithLabels](GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels 'GLOFC.GL4.Buffers.GLSetOfObjectsWithLabels') | Set of GLObjectWithLabels<br/>Add and remove blocks of tagged objects, will clean up empty OWL when required<br/> |
| [GLVertexBufferIndirect](GLOFC_GL4_Buffers_GLVertexBufferIndirect 'GLOFC.GL4.Buffers.GLVertexBufferIndirect') | Class holds a buffer for a vertex, and an set of indirect buffers, both have a defined size <br/>you can add updates to it and remove sections by index<br/> |
  
<a name='GLOFC_GL4_Controls'></a>
## GLOFC.GL4.Controls Namespace
This namespace contains a OFC User Interface which allows you to produce a UI for your GL program  

| Classes | |
| :--- | :--- |
| [GLAutoCheckBoxMenuItem](GLOFC_GL4_Controls_GLAutoCheckBoxMenuItem 'GLOFC.GL4.Controls.GLAutoCheckBoxMenuItem') | Auto check menu item for menu strips<br/> |
| [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') | Base class for all controls<br/> |
| [GLButton](GLOFC_GL4_Controls_GLButton 'GLOFC.GL4.Controls.GLButton') | Button control<br/> |
| [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') | Base class for buttons and checkboxes<br/> |
| [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') | Base class for text buttons and checkboxes<br/> |
| [GLCalendar](GLOFC_GL4_Controls_GLCalendar 'GLOFC.GL4.Controls.GLCalendar') | A calendar control, single date selection<br/> |
| [GLCheckBox](GLOFC_GL4_Controls_GLCheckBox 'GLOFC.GL4.Controls.GLCheckBox') | Check Box control<br/> |
| [GLCheckBoxBase](GLOFC_GL4_Controls_GLCheckBoxBase 'GLOFC.GL4.Controls.GLCheckBoxBase') | Base class for check boxes<br/> |
| [GLComboBox](GLOFC_GL4_Controls_GLComboBox 'GLOFC.GL4.Controls.GLComboBox') | Combo Box control<br/> |
| [GLContextMenu](GLOFC_GL4_Controls_GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu') | Context Menu instance of GLMenuStrip<br/>Use Show() to make it visible and attach to parent.<br/> |
| [GLControlAnimateOpacity](GLOFC_GL4_Controls_GLControlAnimateOpacity 'GLOFC.GL4.Controls.GLControlAnimateOpacity') | Animator for Opacity. Top level controls only.<br/> |
| [GLControlAnimateScale](GLOFC_GL4_Controls_GLControlAnimateScale 'GLOFC.GL4.Controls.GLControlAnimateScale') | Animator for ScaleWindow. Top level controls only.<br/> |
| [GLControlAnimateSize](GLOFC_GL4_Controls_GLControlAnimateSize 'GLOFC.GL4.Controls.GLControlAnimateSize') | Animator for size<br/> |
| [GLControlAnimateTimeBase](GLOFC_GL4_Controls_GLControlAnimateTimeBase 'GLOFC.GL4.Controls.GLControlAnimateTimeBase') | Animation Time Base class to provide most of the animation control logic<br/> |
| [GLControlAnimateTranslate](GLOFC_GL4_Controls_GLControlAnimateTranslate 'GLOFC.GL4.Controls.GLControlAnimateTranslate') | Animator to move control<br/> |
| [GLControlDisplay](GLOFC_GL4_Controls_GLControlDisplay 'GLOFC.GL4.Controls.GLControlDisplay') | Control display implements a GLWindowControl interface to hook to GLWinFormControl<br/>And implements the top level control which holds all other controls as children.<br/> |
| [GLDataGridView](GLOFC_GL4_Controls_GLDataGridView 'GLOFC.GL4.Controls.GLDataGridView') | Data Grid View control<br/>Control does not support editing - viewing only.<br/> |
| [GLDataGridViewCellBase](GLOFC_GL4_Controls_GLDataGridViewCellBase 'GLOFC.GL4.Controls.GLDataGridViewCellBase') | Base class for various cell types<br/> |
| [GLDataGridViewCellButton](GLOFC_GL4_Controls_GLDataGridViewCellButton 'GLOFC.GL4.Controls.GLDataGridViewCellButton') | Data grid view cell with a button.<br/>Inherited from GLButton. Note most of the GLBaseControl functionality GLButton inherits is not applicable and should not be used.<br/>The mouse call backs are implemented (MouseClick etc)<br/> |
| [GLDataGridViewCellImage](GLOFC_GL4_Controls_GLDataGridViewCellImage 'GLOFC.GL4.Controls.GLDataGridViewCellImage') | Data grid view cell with image content<br/> |
| [GLDataGridViewCellStyle](GLOFC_GL4_Controls_GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle') | Class to hold style of cells, either content, row or header cells.<br/>Styles are inherited in this manner:<br/>* Odd rows: GLDataGridView.DefaultCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style<br/>* Even rows: GLDataGridView.DefaultCellStyle - GLDataGridView.DefaultAltRowCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style<br/>* Column headers: GLDataGridView.DefaultColumnHeaderStyle - GLDataGridViewColumn.HeaderStyle<br/>* Row headers: GLDataGridView.DefaultRowHeaderStyle - GLDataGridViewRow.HeaderStyle<br/> |
| [GLDataGridViewCellText](GLOFC_GL4_Controls_GLDataGridViewCellText 'GLOFC.GL4.Controls.GLDataGridViewCellText') | Data grid view cell with text content<br/> |
| [GLDataGridViewColumn](GLOFC_GL4_Controls_GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn') | Data Grid View column<br/> |
| [GLDataGridViewRow](GLOFC_GL4_Controls_GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow') | Data Grid View Row<br/> |
| [GLDataGridViewSorts](GLOFC_GL4_Controls_GLDataGridViewSorts 'GLOFC.GL4.Controls.GLDataGridViewSorts') | Custom Sorts for data grid view<br/> |
| [GLDateTimePicker](GLOFC_GL4_Controls_GLDateTimePicker 'GLOFC.GL4.Controls.GLDateTimePicker') | A date time picker<br/> |
| [GLFlowLayoutPanel](GLOFC_GL4_Controls_GLFlowLayoutPanel 'GLOFC.GL4.Controls.GLFlowLayoutPanel') | Flow Layout panel<br/> |
| [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') | Base class for controls with Fore Color<br/> |
| [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') | Base class for controls with Fore Color and Text<br/> |
| [GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm') | A Form control<br/>Forms are usually placed below DisplayControl, but can act as movable controls inside other controls<br/> |
| [GLFormConfigurable](GLOFC_GL4_Controls_GLFormConfigurable 'GLOFC.GL4.Controls.GLFormConfigurable') | Configurable Form, allowing simple setup of a forms content.<br/>Forms are autosized to content. <br/>They default to not being resizable. For resizable forms, turn off AutoSize after adding the form to the parent, and set Resizable or Movable properties.<br/>They can have a entries with AnchorType=DialogButtonLine, which autoarranges the items along a dialog line at the bottom of all other content<br/> |
| [GLGroupBox](GLOFC_GL4_Controls_GLGroupBox 'GLOFC.GL4.Controls.GLGroupBox') | Group box panel control<br/> |
| [GLHorizontalScrollBar](GLOFC_GL4_Controls_GLHorizontalScrollBar 'GLOFC.GL4.Controls.GLHorizontalScrollBar') | Horizontal scroll bar<br/> |
| [GLImage](GLOFC_GL4_Controls_GLImage 'GLOFC.GL4.Controls.GLImage') | A Image control<br/> |
| [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') | Image Base class<br/> |
| [GLLabel](GLOFC_GL4_Controls_GLLabel 'GLOFC.GL4.Controls.GLLabel') | Label control<br/> |
| [GLListBox](GLOFC_GL4_Controls_GLListBox 'GLOFC.GL4.Controls.GLListBox') | List box control<br/> |
| [GLMenuItem](GLOFC_GL4_Controls_GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem') | Menu item for Menu strip control<br/> |
| [GLMenuStrip](GLOFC_GL4_Controls_GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip') | A Horizonal or vertical menu strip<br/> |
| [GLMessageBox](GLOFC_GL4_Controls_GLMessageBox 'GLOFC.GL4.Controls.GLMessageBox') | Message box form<br/> |
| [GLMultiLineTextBox](GLOFC_GL4_Controls_GLMultiLineTextBox 'GLOFC.GL4.Controls.GLMultiLineTextBox') | Multi line text box control<br/> |
| [GLNumberBox&lt;T&gt;](GLOFC_GL4_Controls_GLNumberBox_T_ 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;') | Text box for numbers control<br/> |
| [GLNumberBoxDouble](GLOFC_GL4_Controls_GLNumberBoxDouble 'GLOFC.GL4.Controls.GLNumberBoxDouble') | Number box for doubles<br/> |
| [GLNumberBoxFloat](GLOFC_GL4_Controls_GLNumberBoxFloat 'GLOFC.GL4.Controls.GLNumberBoxFloat') | 1<br/>            Number box for floats<br/>             |
| [GLNumberBoxLong](GLOFC_GL4_Controls_GLNumberBoxLong 'GLOFC.GL4.Controls.GLNumberBoxLong') | Number box for long<br/> |
| [GLPanel](GLOFC_GL4_Controls_GLPanel 'GLOFC.GL4.Controls.GLPanel') | Panel control. Used to encapsulate other controls inside it.<br/> |
| [GLScrollBar](GLOFC_GL4_Controls_GLScrollBar 'GLOFC.GL4.Controls.GLScrollBar') | Scroll bar control, horizontal or vertical<br/> |
| [GLScrollBarTheme](GLOFC_GL4_Controls_GLScrollBarTheme 'GLOFC.GL4.Controls.GLScrollBarTheme') | This is the themeing class for a scroll bar. One is attached to each scroll bar. It can be shared between multiple scroll bars on some controls.<br/> |
| [GLScrollPanel](GLOFC_GL4_Controls_GLScrollPanel 'GLOFC.GL4.Controls.GLScrollPanel') | Scroll panel control.<br/>Must not be a child of GLControlDisplay<br/> |
| [GLScrollPanelScrollBar](GLOFC_GL4_Controls_GLScrollPanelScrollBar 'GLOFC.GL4.Controls.GLScrollPanelScrollBar') | Panel with scroll bar<br/> |
| [GLSubmenuMenuItem](GLOFC_GL4_Controls_GLSubmenuMenuItem 'GLOFC.GL4.Controls.GLSubmenuMenuItem') | Sub Menu item for menu strips<br/> |
| [GLTabControl](GLOFC_GL4_Controls_GLTabControl 'GLOFC.GL4.Controls.GLTabControl') | Tab Control<br/> |
| [GLTableLayoutPanel](GLOFC_GL4_Controls_GLTableLayoutPanel 'GLOFC.GL4.Controls.GLTableLayoutPanel') | Table layout panel, using the Row and Column properties of controls to assign them to cells<br/> |
| [GLTabPage](GLOFC_GL4_Controls_GLTabPage 'GLOFC.GL4.Controls.GLTabPage') | Tab page Control<br/> |
| [GLTextBox](GLOFC_GL4_Controls_GLTextBox 'GLOFC.GL4.Controls.GLTextBox') | Text Box, a MultiLineTextBox with MultiLineMode turned off<br/> |
| [GLTextBoxAutoComplete](GLOFC_GL4_Controls_GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete') | A single line text box control with autocomplete<br/>Set InErrorCondition if required, next text entry will clear text box.<br/> |
| [GLToolTip](GLOFC_GL4_Controls_GLToolTip 'GLOFC.GL4.Controls.GLToolTip') | Tool tip class.<br/>If added to GLControlDisplay, and AutomaticDelay>0 it acts as a global tooltip and displays the tooltip of the current mouseover control<br/>If added to another form or AutomaticDelay = 0, its manual and you need to call Show() to display it and Hide() to remove it.<br/> |
| [GLUpDownControl](GLOFC_GL4_Controls_GLUpDownControl 'GLOFC.GL4.Controls.GLUpDownControl') | Up down control<br/> |
| [GLVerticalScrollBar](GLOFC_GL4_Controls_GLVerticalScrollBar 'GLOFC.GL4.Controls.GLVerticalScrollBar') | Vertical scroll bar<br/> |

| Interfaces | |
| :--- | :--- |
| [GLDataGridViewCell](GLOFC_GL4_Controls_GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell') | Data grid view cell interface<br/> |
| [IGLControlAnimation](GLOFC_GL4_Controls_IGLControlAnimation 'GLOFC.GL4.Controls.IGLControlAnimation') | Interface for Animators<br/> |
  
<a name='GLOFC_GL4_Operations'></a>
## GLOFC.GL4.Operations Namespace
Operations are actions that can be inserted into the renderlist either as a shader (robjects.Add(new Operation()))  
or as a Renderable item (robject.Add(shader, new Operation()) ).  They can execute tasks  
such as clearing the depth buffer or controlling stencilling and will be executed in line with the renders  

| Classes | |
| :--- | :--- |
| [GLOperationBeginConditionalRender](GLOFC_GL4_Operations_GLOperationBeginConditionalRender 'GLOFC.GL4.Operations.GLOperationBeginConditionalRender') | Begin condition render on objects in list<br/> |
| [GLOperationClearBuffer](GLOFC_GL4_Operations_GLOperationClearBuffer 'GLOFC.GL4.Operations.GLOperationClearBuffer') | Clear one or more buffers<br/> |
| [GLOperationClearDepthBuffer](GLOFC_GL4_Operations_GLOperationClearDepthBuffer 'GLOFC.GL4.Operations.GLOperationClearDepthBuffer') | Clear depth buffer operation<br/> |
| [GLOperationClearStencilBuffer](GLOFC_GL4_Operations_GLOperationClearStencilBuffer 'GLOFC.GL4.Operations.GLOperationClearStencilBuffer') | Clear stencil buffer<br/> |
| [GLOperationEndConditionalRender](GLOFC_GL4_Operations_GLOperationEndConditionalRender 'GLOFC.GL4.Operations.GLOperationEndConditionalRender') | End the condition render, pair with start the conditional render operation.<br/> |
| [GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery') | End a query operation<br/> |
| [GLOperationEndQueryBuffer](GLOFC_GL4_Operations_GLOperationEndQueryBuffer 'GLOFC.GL4.Operations.GLOperationEndQueryBuffer') | Operation which unbinds the query buffer. Use if your writing the results of a query to a query buffer.<br/>must be called to clear the query binding after all conditional work has been done.<br/> |
| [GLOperationEndTransformFeedback](GLOFC_GL4_Operations_GLOperationEndTransformFeedback 'GLOFC.GL4.Operations.GLOperationEndTransformFeedback') | Object to end transform feedback set up by GLOperationTransformFeedback<br/> |
| [GLOperationFenceSync](GLOFC_GL4_Operations_GLOperationFenceSync 'GLOFC.GL4.Operations.GLOperationFenceSync') | Sync Operations<br/> |
| [GLOperationNull](GLOFC_GL4_Operations_GLOperationNull 'GLOFC.GL4.Operations.GLOperationNull') | Null operation, useful just to allow StartAction to be called at this point<br/> |
| [GLOperationQuery](GLOFC_GL4_Operations_GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery') | Query operation to begin a query<br/> |
| [GLOperationQueryTimeStamp](GLOFC_GL4_Operations_GLOperationQueryTimeStamp 'GLOFC.GL4.Operations.GLOperationQueryTimeStamp') | Query for returning timestamp from openGL<br/> |
| [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') | This is the base class for Operations.<br/>Classes derived from this use Execute(matrixcalc) to perform work at that point in the render<br/>As this inherits from both IGLRenderableItem and IGLProgramShader there many unused interfaces<br/> |
| [GLOperationScissors](GLOFC_GL4_Operations_GLOperationScissors 'GLOFC.GL4.Operations.GLOperationScissors') | Operations on Scissors.<br/> |
| [GLOperationScissorsOff](GLOFC_GL4_Operations_GLOperationScissorsOff 'GLOFC.GL4.Operations.GLOperationScissorsOff') | Turn off scissors<br/> |
| [GLOperationSetStencil](GLOFC_GL4_Operations_GLOperationSetStencil 'GLOFC.GL4.Operations.GLOperationSetStencil') | Quick stencil setup <br/> |
| [GLOperationStencilClear](GLOFC_GL4_Operations_GLOperationStencilClear 'GLOFC.GL4.Operations.GLOperationStencilClear') | Use to clear stencil<br/> |
| [GLOperationStencilOff](GLOFC_GL4_Operations_GLOperationStencilOff 'GLOFC.GL4.Operations.GLOperationStencilOff') | Use to turn stencilling off<br/> |
| [GLOperationStencilOnlyIf](GLOFC_GL4_Operations_GLOperationStencilOnlyIf 'GLOFC.GL4.Operations.GLOperationStencilOnlyIf') | Use after drawing, to set up next draw with stencil conditions, full control<br/> |
| [GLOperationStencilOnlyIfEqual](GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfEqual') | Use after drawing, to set up next draw with stencil condition equal<br/> |
| [GLOperationStencilOnlyIfGreater](GLOFC_GL4_Operations_GLOperationStencilOnlyIfGreater 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfGreater') | Use after drawing, to set up next draw with stencil condition greater<br/> |
| [GLOperationStencilOnlyIfLess](GLOFC_GL4_Operations_GLOperationStencilOnlyIfLess 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfLess') | Use after drawing, to set up next draw with stencil condition less<br/> |
| [GLOperationTransformFeedback](GLOFC_GL4_Operations_GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback') | Operations for transform feedback<br/> |
  
<a name='GLOFC_GL4_Shaders'></a>
## GLOFC.GL4.Shaders Namespace
This namespace contains the four types of shaders base classes:  
* Compute shaders - all compute shaders inherit from this class  
* Pipeline - all pipeline component shaders are attached to this class to form a pipeline shader  
* ShaderPipelineComponentShaderBase - all pipeline shader components (vertex, fragment etc) inherit from this class so they can be inserted into the pipeline class  
* ShaderStandard - all standard shaders inherit from this class. Standard shaders are unitary and have all the shaders types inside them and are compiled as a whole.  

| Classes | |
| :--- | :--- |
| [GLShaderCompute](GLOFC_GL4_Shaders_GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute') | Compute Shader class. Inherit from this to make a compute shader <br/>You can either run it directly, or you can add it to a RenderableList to mix it with renderable items<br/> |
| [GLShaderPipeline](GLOFC_GL4_Shaders_GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') | Inherit from this to make a shader which uses a set of pipeline shaders (from ShaderPipelineShadersBase) to make up your whole shader<br/>A pipeline shader has a Start(), called by RenderableList when the shader is started. This calls all the Start() in each ShaderPipelineShaderBase<br/>StartAction, an optional hook to supply more start functionality<br/>A Finish() to clean up. This calls all the Finish() in each ShaderPipelineShaderBase<br/>FinishAction, an optional hook to supply more finish functionality<br/> |
| [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') | Base class for all pipeline shaders parts. Derive from this to create a pipeline shader<br/>Once compiled and linked these are added to a GLShaderPipeline to form a complete shader<br/> |
| [GLShaderStandard](GLOFC_GL4_Shaders_GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard') | Inherit from this if you have a shader which items makes its own set of vertext/fragment shaders all in one go, non pipelined<br/>A program shader has a Start(), called by RenderableList when the shader is started<br/>StartAction, an optional hook to supply more start functionality<br/>A Finish() to clean up<br/>FinishAction, an optional hook to supply more finish functionality<br/>You can use the CompileAndLink() function to quickly compile and link multiple shaders<br/> |
  
<a name='GLOFC_GL4_Shaders_Basic'></a>
## GLOFC.GL4.Shaders.Basic Namespace
This namespace contains complete basic shaders for:  
* color.  
* texture.  
* model and world translations.   
* Sinewave tesselations.  

| Classes | |
| :--- | :--- |
| [GLColorShaderObjectTranslation](GLOFC_GL4_Shaders_Basic_GLColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLColorShaderObjectTranslation') | Translation shader with vertex colours<br/>Requires:<br/>     location 0 vec4 positions of model<br/>     location 1 vec4 colours of each vertex<br/>     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock<br/>     uniform 22 matrix4 transform of model->world positions, supply using per object binding<br/> |
| [GLColorShaderWorld](GLOFC_GL4_Shaders_Basic_GLColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLColorShaderWorld') | Fixed position shader with vertex colours<br/>Requires:<br/>     location 0 vec4 positions of world positions<br/>     location 1 vec4 colours of each vertex<br/>     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock<br/> |
| [GLFixedColorShaderObjectTranslation](GLOFC_GL4_Shaders_Basic_GLFixedColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderObjectTranslation') | Translation shader with vertex colours, fixed colour<br/>Requires:<br/>     location 0 vec4 positions of model<br/>     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock<br/>     uniform 22 matrix4 transform of model->world positions, supply using per object binding<br/> |
| [GLFixedColorShaderWorld](GLOFC_GL4_Shaders_Basic_GLFixedColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderWorld') | Fixed position shader with fixed colour<br/>Requires:<br/>     location 0 vec4 positions of world positions<br/>     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock<br/> |
| [GLMultipleTexturedBlended](GLOFC_GL4_Shaders_Basic_GLMultipleTexturedBlended 'GLOFC.GL4.Shaders.Basic.GLMultipleTexturedBlended') | Shader, allows blending of multiple images, and selection of image base through matrix/position<br/>instanced position.  Allows you to throw multiple blending differing images at random positions and common rotations.<br/> |
| [GLTesselationShaderSinewave](GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewave 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewave') | Shader, with tesselation, and Y change in amp using sin <br/> |
| [GLTesselationShaderSinewaveAutoscale](GLOFC_GL4_Shaders_Basic_GLTesselationShaderSinewaveAutoscale 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscale') | Shader, with tesselation, and Y change in amp using sin, autoscale <br/> |
| [GLTexturedShader2DBlendWorld](GLOFC_GL4_Shaders_Basic_GLTexturedShader2DBlendWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShader2DBlendWorld') | Texture, translation, 2d blend<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions<br/>     location 1 : vec2 texture co-ords<br/>     tex binding 1 : textureObject : 2D array texture of two bitmaps, 0 and 1.<br/>     uniform block 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform<br/>     uniform 30 : uniform float blend between the two texture<br/> |
| [GLTexturedShaderObjectCommonTranslation](GLOFC_GL4_Shaders_Basic_GLTexturedShaderObjectCommonTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectCommonTranslation') | Texture, translation, common translation<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions<br/>     location 1 : vec2 texture co-ords<br/>     tex binding 1 : textureObject : 2D <br/>     uniform block 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform<br/>     uniform 23 : commontransform: mat4 transform<br/> |
| [GLTexturedShaderObjectTranslation](GLOFC_GL4_Shaders_Basic_GLTexturedShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectTranslation') | Texture, translation<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions<br/>     location 1 : vec2 texture co-ords<br/>     tex binding 1 : textureObject : 2D <br/>     uniform 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform<br/> |
| [GLTexturedShaderWorld](GLOFC_GL4_Shaders_Basic_GLTexturedShaderWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWorld') | Texture, world co-ords<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions world coords<br/>     location 1 : vec2 texture co-ords<br/>     tex binding 1 : textureObject : 2D <br/>     uniform 0 : GL MatrixCalc<br/> |
| [GLUniformColorShaderObjectTranslation](GLOFC_GL4_Shaders_Basic_GLUniformColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLUniformColorShaderObjectTranslation') | Translation shader with vertex colours, fixed colour<br/>Requires:<br/>     location 0 vec4 positions of model<br/>     uniform 0 standard Matrix uniform block GLMatrixCalcUniformBlock<br/>     uniform 22 matrix4 transform of model->world positions, supply using per object binding<br/>     uniform 25 colour of object<br/> |
  
<a name='GLOFC_GL4_Shaders_Compute'></a>
## GLOFC.GL4.Shaders.Compute Namespace
This namespace contains compute shaders  

| Classes | |
| :--- | :--- |
| [ComputeShaderGaussian](GLOFC_GL4_Shaders_Compute_ComputeShaderGaussian 'GLOFC.GL4.Shaders.Compute.ComputeShaderGaussian') | Compute shader, 1D gaussian distribution, 8x8x8 multiple <br/>Requires:<br/>     1D texture to write to, bound on binding point<br/> |
| [ComputeShaderNoise3D](GLOFC_GL4_Shaders_Compute_ComputeShaderNoise3D 'GLOFC.GL4.Shaders.Compute.ComputeShaderNoise3D') | Compute shader, 3d noise, 8x8x8 multiple<br/>Requires:<br/>    3D texture to write to, bound on binding point<br/> |
  
<a name='GLOFC_GL4_Shaders_Fragment'></a>
## GLOFC.GL4.Shaders.Fragment Namespace
This namespace contains pipeline fragment shaders.  

| Classes | |
| :--- | :--- |
| [GLPLFragmentIDShaderColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentIDShaderColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentIDShaderColor') | Shader, Fixed shader of one of six colours based on primitive ID, selectable divisor, mostly for testing<br/> |
| [GLPLFragmentShaderBindlessTexture](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture') | Pipeline shader, texture shader,<br/>renders an texture ARB dependent either on primitive number/2 (so to be used with a triangle strip) or image id in location 2<br/>with alphablending and discard if transparent<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord <br/>     location 3 : flat in wvalue for opacity control (if enabled by usealphablending)<br/>     location 4 : image id (if useprimidover2=false)<br/>     uniform binding config: ARB bindless texture handles, int 64s<br/>     location 24 : uniform of texture offset (written by start automatically)<br/> |
| [GLPLFragmentShaderFixedColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderFixedColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor') | Pipeline shader, Fixed Colour fragment shader<br/>Requires: No inputs <br/> |
| [GLPLFragmentShaderTexture](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture') | Shader for a 2D texture bound with 2D vertexes<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     texture : 2D texture bound on binding point<br/> |
| [GLPLFragmentShaderTexture2DBlend](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DBlend 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend') | Shader, 2d texture array (0,1), 2d co-ords, with blend between them via a uniform<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.<br/>     location 30 : uniform float blend between the two texture<br/> |
| [GLPLFragmentShaderTexture2DDiscard](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DDiscard 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard') | Shader for a 2D array texture with discard<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     location 1 : flat in imageno to select, less than 0 discard<br/>     texture : 2D texture bound on binding point<br/> |
| [GLPLFragmentShaderTexture2DIndexed](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexed 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed') | Shader for a 2D Array texture bound using instance to pick between them. Use with GLVertexShaderTextureMatrixTransform<br/>discard if alpha is too small or replace with colour<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     location 2 : vs_in.vs_instance - instance id to pick texture (added by offset in constructor)E. <br/>     location 3 : alpha (if alpha blend enabled) float<br/>     tex binding : textureObject : 2D Array texture<br/> |
| [GLPLFragmentShaderTexture2DIndexMulti](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTexture2DIndexMulti 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti') | Shader for an array of 2D Array textures.<br/>vs_instance input is used to pick array and 2d depth image<br/>Discard if small alpha<br/>Use with GLVertexShaderTextureMatrixTransform<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     location 2 : vs_in.vs_instance - instance id/texture offset. <br/>                 bits 0..15 = image index in texture array, bits 16.. texture array to pick <br/>     location 3 : alpha (if alpha blend enabled) float<br/>     tex binding [N..] : textureObject : 2D textures, multiple ones. select<br/> |
| [GLPLFragmentShaderTextureOffset](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureOffset 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset') | Shader for a 2D texture bound with a variable texture offset<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord<br/>     tex binding X : textureObject : 2D texture<br/>Pipeline shader, Co-ords are from a triangle strip<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord <br/>     tex binding 1 : textureObject : 2D array texture of two bitmaps, 0 and 1.<br/>     location 24 : uniform of texture offset (written by start automatically)<br/> |
| [GLPLFragmentShaderTextureTriStrip](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStrip 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip') | Shader, Co-ords are from a triangle strip, with a vertexid which must be modulo 4 aligned for the first primitive. <br/>vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord <br/>     location 2 : flat in vertexid, used to work out the primitive.  vertex's id starts must be module 4 aligned<br/>     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.<br/>     location 24 : uniform of texture offset (written by start automatically)<br/> |
| [GLPLFragmentShaderTextureTriStripColorReplace](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderTextureTriStripColorReplace 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace') | Shader, Co-ords are from a triangle strip, with a vertexid which must be modulo 4 aligned for the first primitive. <br/>vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)<br/>Requires:<br/>     location 0 : vs_texturecoordinate : vec2 of texture co-ord <br/>     location 2 : flat in vertexid, used to work out the primitive.  vertex's id starts must be module 4 aligned<br/>     location 3 : colour for the replacement value<br/>     tex binding : textureObject : 2D array texture of two bitmaps, 0 and 1.<br/>     location 24 : uniform of texture offset (written by start automatically)<br/> |
| [GLPLFragmentShaderUniformColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderUniformColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor') | Pipeline shader, uniform decides colour, use GLRenderDataTranslationRotationColour or similar to set the uniform on a per draw basis<br/>Requires:<br/>     uniform : vec4 of colour<br/> |
| [GLPLFragmentShaderVSColor](GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderVSColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderVSColor') | Vertex shader colour pass to it <br/>Requires:<br/>     location 0 : vec4 of colour<br/> |
  
<a name='GLOFC_GL4_Shaders_Geo'></a>
## GLOFC.GL4.Shaders.Geo Namespace
This namespace contains pipeline geo shaders.  

| Classes | |
| :--- | :--- |
| [GLPLGeoShaderFindTriangles](GLOFC_GL4_Shaders_Geo_GLPLGeoShaderFindTriangles 'GLOFC.GL4.Shaders.Geo.GLPLGeoShaderFindTriangles') | Geo shader, find triangle under cursor. Combine with your chosen vertex shader feeding in ProjectionModelMatrix values<br/>using a RenderableItem. Call SetScreenCoords before render executes <br/>Optional call SetGroup to pass in a group number for the results to pass it back out<br/>Call GetResult after Executing the shader/RI combo. <br/>Requires:<br/>    gl_in positions triangles<br/>    2 : instance[] instance number. <br/>    4 : drawid[] instance number. <br/>output to buffer bound structure Positions<br/> |
  
<a name='GLOFC_GL4_Shaders_Sprites'></a>
## GLOFC.GL4.Shaders.Sprites Namespace
This namespace contains sprite shaders  

| Classes | |
| :--- | :--- |
| [GLPointSpriteShader](GLOFC_GL4_Shaders_Sprites_GLPointSpriteShader 'GLOFC.GL4.Shaders.Sprites.GLPointSpriteShader') | Point sprite shader based on eye position vs sprite position.  Needs point sprite on and program point size <br/> |
  
<a name='GLOFC_GL4_Shaders_Stars'></a>
## GLOFC.GL4.Shaders.Stars Namespace
This namespace contains shaders for star textures and corona  

| Classes | |
| :--- | :--- |
| [GLPLStarSurfaceFragmentShader](GLOFC_GL4_Shaders_Stars_GLPLStarSurfaceFragmentShader 'GLOFC.GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader') | Star surface shader<br/> |
| [GLShaderStarCorona](GLOFC_GL4_Shaders_Stars_GLShaderStarCorona 'GLOFC.GL4.Shaders.Stars.GLShaderStarCorona') | Star Corona shader<br/> |
  
<a name='GLOFC_GL4_Shaders_Tesselation'></a>
## GLOFC.GL4.Shaders.Tesselation Namespace
This namespace contains pipeline tesselation shaders  

| Classes | |
| :--- | :--- |
| [GLPLTesselationControl](GLOFC_GL4_Shaders_Tesselation_GLPLTesselationControl 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationControl') | Shader, Tesselation , select tess level<br/>Requires:<br/>    gl_in<br/>    1: worldposinstance<br/>    2: instance<br/>Output:<br/>    gl_out<br/>    1: tcs_worldposinstance<br/>    2: tcs_instance <br/> |
| [GLPLTesselationEvaluateSinewave](GLOFC_GL4_Shaders_Tesselation_GLPLTesselationEvaluateSinewave 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave') | Shader, Tesselation Control, with sinewave<br/>Requires:<br/>    gl_in<br/>    1: tcs_worldposinstance - w holds the image no. image no bit16 = don't animate.<br/>    2: tcs_instance<br/>Output:<br/>    0: vs_textureCoordinate<br/>    1: imageno - from w in tcs_worldposinstance<br/>     2: instance number from first vertex of primitive<br/> |
  
<a name='GLOFC_GL4_Shaders_Vertex'></a>
## GLOFC.GL4.Shaders.Vertex Namespace
This namespace contains pipeline vertex shaders  

| Classes | |
| :--- | :--- |
| [GLPLVertexScaleLookat](GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat 'GLOFC.GL4.Shaders.Vertex.GLPLVertexScaleLookat') | Vertex look at with autoscale, optional uniform common transform, optional generate world pos<br/>output is either model scaled + worldpos, for use by a tes shader<br/>or projectionmodelmatrix * (model+worldpos) for use directly by a frag shader<br/>Input<br/>     location 0 : model position: vec4 vertex array of positions model coords, w is ignored. Scaled/autorotated. Optionally used to compute gl_Position<br/>     location 1 : worldpositions - passed thru to world pos, optionally used to compute gl_Position.<br/>     location 2 : texcoords optionally passed thru to 0<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform configurable: objecttransform: mat4 transform of model before world applied (for rotation/scaling)<br/>Out:<br/>     gl_Position: either model position passed thru scaled/rotated, or if generateworldpos = true then projmodelmatrix * (modelpos+worldpos)<br/>     location 0 : optional tex coords generated<br/>     location 1 : worldpos copied<br/>     location 2 : instance id<br/> |
| [GLPLVertexShaderColorModelObjectTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation') | Shader, Translation, Colour, Modelpos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords. W is ignored<br/>     location 1 : vec4 colour<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 array of transforms<br/>Out:<br/>     gl_Position<br/>     location 0 : vs_color<br/>     location 1 : modelpos<br/> |
| [GLPLVertexShaderColorWorldCoord](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord') | Shader with colour input<br/>Requires:<br/>     location 0 : vec4 positions in world space (W ignored)<br/>     location 1 : vec4 color components<br/>     uniform buffer 0 : standard Matrix uniform block GLMatrixCalcUniformBlock<br/>     uniform 22 : optional offset<br/>Out:<br/>     location 0: vs_color<br/>     gl_Position<br/> |
| [GLPLVertexShaderMatrixQuadTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderMatrixQuadTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture') | Shader for Quads (no model position in, autogenerated model and texture co-ords)<br/>Matrix per Quad, controlling position, rotation, autoscaling, image selection, auto rotation<br/>Requires:<br/>     vertex 4-7 : transform: mat4 array of transforms, one per instance <br/>             [col=3,row=0] is the image index, <br/>             [col=3,row=1] 0 rotate as per matrix, 1 means look at in azimuth, 2 look at in elevation and azimuth, less than 0 means cull primitive<br/>             [col=3,row=2] Fade scaler, 0 = none.  >0 fade out as eye goes in, less than 0 fade in as eye goes in<br/>             [col=3,row=3] Fade Pos, 0 = none.   for fade out formula is alpha = clamp((EyeDistance-fade pos)/Fade scalar,0,1). At EyeDistance less than fadepos, alpha is 0<br/>                                                 for fade in formula is alpha = clamp((fadepos-EyeDistance)/-Fade scalar,0,1). At EyeDistance greater than fadepos, alpha is 0<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : float replacement Y (if enabled)<br/>Out:<br/>     location 0 : vs_textureCoordinate<br/>     location 2 : image index to use<br/>     location 3 : alpha blend to use<br/>     gL_Position<br/> |
| [GLPLVertexShaderModelCommonObjectColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCommonObjectColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor') | Shader, Translation, Color, Common transform, Object transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of model positions<br/>     location 1 : vec4 colours of vertexs<br/>     uniform 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 array of transforms<br/>     uniform 23 : commontransform: mat4 array of transforms<br/>Out:<br/>     location 0 : vs_textureCoordinate<br/>     gl_Position<br/> |
| [GLPLVertexShaderModelCoordWorldAutoscale](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWorldAutoscale 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale') | Pipeline shader, Common Model Translation, Seperate World pos, transform, autoscaling of model due to eyedistance<br/>colour is given by an array of basecolours, and the world position.W selectes the base colour<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords<br/>     location 1 : world-position: vec4 vertex array of world pos for model, instanced.<br/>                  W>=0 selects the base colour to present, W less or equal to -1 disables the model at this position<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)<br/>Out:<br/>     gl_Position<br/>     location 1 modelpos<br/>     location 2 instance id<br/>     location 3 basecolor for fragment shader<br/>     location 4 drawid (4.6) for multidraws<br/> |
| [GLPLVertexShaderModelMatrix](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrix 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix') | Shader, Common Model Translation, Seperate World pos as a matrix, transform of model, common worldpos offset from matrix<br/>base colour taken from transform for colour shader<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords. <br/>     vertex 4-7 : transform: mat4 array of transforms, one per instance. Row[3,0-3] = xyz<br/>             [col=3,row=1] -1 means cull primitive, else used to lookup in colour array and passed to fragment shader as basecolour<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)<br/>     uniform 23 : common transform to move/scale objects<br/>Out:<br/>     gl_Position<br/>     location 1 modelpos<br/>     location 2 instance id<br/>     location 3 basecolour<br/> |
| [GLPLVertexShaderModelMatrixColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrixColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor') | Shader, Matrix Translation, instanced ID colour<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions of model<br/>     location 4 : transform: mat4 array of transforms.. <br/>     uniform buffer 0 : GL MatrixCalc<br/>Out:<br/>     gl_Position<br/>     location 0 : vs_color is based on instance ID (this is used mostly for debugging)<br/>     location 1 : modelpos<br/> |
| [GLPLVertexShaderModelMatrixTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelMatrixTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture') | Shader, Translation, Texture, autoscale and with matrix controlling rotation, position<br/>image scaling with min/max per object<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords<br/>     location 1 : vec2 texture co-ordinates<br/>     location 4 : transform: mat4 array of transforms.  position and rotation only, unit size, with:<br/>                  [0][3] = image min size (autoscale>0)<br/>                  [1][3] = image max size (autoscale>0)<br/>                  [2][3] = image scaling (autoscale>0)<br/>                  [3][3] = image no<br/>     uniform buffer 0 : GL MatrixCalc<br/>Out:<br/>     location 0 : vs_textureCoordinate<br/>     location 1 : modelpos<br/>     location 2 : instance count<br/>     location 4 : transform[3][3] image no value as int<br/>     gl_Position<br/> |
| [GLPLVertexShaderModelObjectTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation') | Shader, Translation, Modelpos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords, W is ignored<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 array of transforms<br/>Out:<br/>     gl_Position<br/>     location 1: modelpos<br/> |
| [GLPLVertexShaderModelTextureTranslation](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTextureTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation') | Shader, Translation, Texture, Modelpos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords, w is ignored<br/>     location 1 : vec2 texture co-ords<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 array of transforms<br/>Out:<br/>     gl_Position<br/>     location 0: vs_textureCoordinate<br/>     location 1: modelpos<br/> |
| [GLPLVertexShaderModelTranslationTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelTranslationTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture') | Shader, Translation, Texture, Common transform, Object transform, Auto Scale<br/>uniform 22 should be supplied via RenderItemData<br/>Requires:<br/>     location 0 : position: vec4 vertex array of model positions<br/>     location 1 : vec2 texture co-ords<br/>     uniform 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 array of transforms<br/>     uniform 23 : commontransform: mat4 array of transforms<br/>Out:<br/>     location 0: vs_textureCoordinate<br/>     gl_Position<br/> |
| [GLPLVertexShaderModelWorldTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture') | Shader, Common Model Translation, Seperate World pos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords, w is ignored<br/>     location 1 : texco-ords <br/>     location 2 : world-position: vec4 vertex array of world pos for model, instanced, w ignored<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)<br/>Out:<br/>     gl_Position<br/>     location 0 : texco<br/>     location 1 : modelpos<br/>     location 2 : instance id<br/> |
| [GLPLVertexShaderModelWorldUniform](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldUniform 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform') | Shader, Model co-ords with uniform 22 being set up by render list with world offset<br/>colour is given by an array of basecolours, and the world position.W selectes the base colour<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions model coords<br/>     uniform buffer 0 : GL MatrixCalc<br/>     uniform 22 : World position offset, W selects base colour, -1 turns off <br/>Out:<br/>     gl_Position<br/>     location 1 modelpos<br/>     location 2 instance id<br/>     location 3 basecolor for fragment shader<br/>     location 4 drawid (4.6) for multidraws<br/> |
| [GLPLVertexShaderScreenTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderScreenTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture') | Shader, Texture, real screen coords (0-glcontrol.Width,0-glcontrol.height, 0,0 at top left)<br/>Requires:<br/>     location 0 : position: vec4 vertex array of real screen coords in the x/y/z slots.  w is passed thru on out 3<br/>     uniform buffer 0 : GL MatrixCalc with ScreenMatrix set up<br/>Out:<br/>     gl_Position<br/>     location 0 : vec2 vs_textureCoordinate per triangle strip rules<br/>     location 1 : worldpos<br/>     location 2 : flat out vertexid to tell the frag shader what vertex its on instead of using primitive_ID which does not work with primitive restart (does no reset).<br/>     location 3 : flat out w for fragshader.<br/>      |
| [GLPLVertexShaderViewSpace](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderViewSpace 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderViewSpace') | Shader, Vertex have already been modelview transformed. Perform projection view. Co-ords are in model view values<br/>Requires:<br/>     location 0 : vec4 positions<br/>     uniform buffer 0 : standard Matrix uniform block GLMatrixCalcUniformBlock<br/> |
| [GLPLVertexShaderWorldCoord](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord') | Shader, No extra translation, direct move, but with posibility of using external Y<br/>Requires:<br/>     location 0 : vec4 positions (W ignored)<br/>     uniform buffer 0 : standard Matrix uniform block GLMatrixCalcUniformBlock<br/>     uniform 22 : float Y optional<br/> |
| [GLPLVertexShaderWorldPalletColor](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldPalletColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor') | Shader Colours<br/>Requires:<br/>     location 0 : position: vec4 vertex array of world positions, w = colour image index,  fixed Y if required<br/>     uniform buffer 0 : GL MatrixCalc with ScreenMatrix set up<br/>Out:<br/>     location 0: vs_color<br/>     gl_Position<br/> |
| [GLPLVertexShaderWorldTexture](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture') | Shader, Texture, Modelpos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions<br/>     location 1 : vec2 texture co-ords<br/>     uniform buffer 0 :  : GL MatrixCalc<br/>Out:<br/>     gl_Position<br/>     location 0 : vs_textureCoordinate<br/>     location 1 : modelpos<br/> |
| [GLPLVertexShaderWorldTextureTriStrip](GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStrip 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip') | Pipeline shader, Texture, Worldpos, transform<br/>Requires:<br/>     location 0 : position: vec4 vertex array of positions. W contains encoded red, next green, blue in 24 bit quantity<br/>     uniform buffer 0 : GL MatrixCalc<br/>Out:<br/>     gl_Position<br/>     location 0 : vs_textureCoordinate per triangle strip rules - use a fragment shader which understands the order (GLPLFragmentShaderTextureTriStrip)<br/>     location 1 : worldpos<br/>     location 2 : flat out vertexid to tell the frag shader what vertex its on instead of using primitive_ID which does not work with primitive restart (does no reset).<br/>     location 3 : flat out color carried in vertex as a packed RGB value from input location 0 w co-ord<br/> |
  
<a name='GLOFC_GL4_Shaders_Volumetric'></a>
## GLOFC.GL4.Shaders.Volumetric Namespace
This namespace contains pipeline volumentic shaders  

| Classes | |
| :--- | :--- |
| [GLPLGeometricShaderVolumetric](GLOFC_GL4_Shaders_Volumetric_GLPLGeometricShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric') | Geometric shader for volumetric shading<br/>Requires:<br/>    No vertex gl_position is fed in<br/>    Location 0: Instance count from vertex shader is used<br/>    uniform buffer: Volumetric info containing the point block and slice information - see shader<br/> |
| [GLPLVertexShaderVolumetric](GLOFC_GL4_Shaders_Volumetric_GLPLVertexShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric') | Vertex shader for volumetric shading.  <br/> |
  
<a name='GLOFC_GL4_ShapeFactory'></a>
## GLOFC.GL4.ShapeFactory Namespace
These factory classes allow you to create some common shapes for use in drawing  

| Classes | |
| :--- | :--- |
| [GLCubeObjectFactory](GLOFC_GL4_ShapeFactory_GLCubeObjectFactory 'GLOFC.GL4.ShapeFactory.GLCubeObjectFactory') | Shape factory for cubes<br/> |
| [GLCylinderObjectFactory](GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory 'GLOFC.GL4.ShapeFactory.GLCylinderObjectFactory') | Shape factory for cylinders<br/> |
| [GLPointsFactory](GLOFC_GL4_ShapeFactory_GLPointsFactory 'GLOFC.GL4.ShapeFactory.GLPointsFactory') | Shape factory for Points<br/> |
| [GLShapeObjectFactory](GLOFC_GL4_ShapeFactory_GLShapeObjectFactory 'GLOFC.GL4.ShapeFactory.GLShapeObjectFactory') | Shade factory for lines<br/> |
| [GLSphereObjectFactory](GLOFC_GL4_ShapeFactory_GLSphereObjectFactory 'GLOFC.GL4.ShapeFactory.GLSphereObjectFactory') | Shape factory for spheres<br/> |
| [GLTapeObjectFactory](GLOFC_GL4_ShapeFactory_GLTapeObjectFactory 'GLOFC.GL4.ShapeFactory.GLTapeObjectFactory') | Shape factor for tapes<br/> |
  
<a name='GLOFC_GL4_Textures'></a>
## GLOFC.GL4.Textures Namespace
These classes handle textures  

| Classes | |
| :--- | :--- |
| [GLBindlessTextureHandleBlock](GLOFC_GL4_Textures_GLBindlessTextureHandleBlock 'GLOFC.GL4.Textures.GLBindlessTextureHandleBlock') | A bindless texture buffer<br/>This is a Data Block (a Buffer) with ArbID handles in it.<br/> |
| [GLTexture1D](GLOFC_GL4_Textures_GLTexture1D 'GLOFC.GL4.Textures.GLTexture1D') | 1 Dimensional texture<br/> |
| [GLTexture1DArray](GLOFC_GL4_Textures_GLTexture1DArray 'GLOFC.GL4.Textures.GLTexture1DArray') | 1 Dimensional array texture. <br/> |
| [GLTexture2D](GLOFC_GL4_Textures_GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D') | 2 Dimensional texture<br/> |
| [GLTexture2DArray](GLOFC_GL4_Textures_GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray') | 2 Dimensional array texture. 2d arrays do not interpolate between z pixels, unlike 3d textures<br/> |
| [GLTexture3D](GLOFC_GL4_Textures_GLTexture3D 'GLOFC.GL4.Textures.GLTexture3D') | 3 Dimensional array texture. 3d arrays interpolate between z pixels<br/> |
| [GLTextureBase](GLOFC_GL4_Textures_GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') | Base class for all texture types. Abstract class so cannot be instanced itself.<br/> |
  
<a name='GLOFC_GL4_Wavefront'></a>
## GLOFC.GL4.Wavefront Namespace
These classes handle taking wavefront objects and generating GL4 renders  

| Classes | |
| :--- | :--- |
| [GLWavefrontObjCreator](GLOFC_GL4_Wavefront_GLWavefrontObjCreator 'GLOFC.GL4.Wavefront.GLWavefrontObjCreator') | This class takes a list of waveform objects, and creates shaders/renderable items to represent them, adding them<br/>to the GLItemsList and GLRenderProgramSortedList.<br/> |
  
<a name='GLOFC_Utils'></a>
## GLOFC.Utils Namespace
Set of utilities for use by OFC and exposed for use by implementors  

| Classes | |
| :--- | :--- |
| [BitMapHelpers](GLOFC_Utils_BitMapHelpers 'GLOFC.Utils.BitMapHelpers') | Static Class to help draw bitmaps<br/> |
| [ObjectExtensionsColors](GLOFC_Utils_ObjectExtensionsColors 'GLOFC.Utils.ObjectExtensionsColors') | Static extensions for helping with Color<br/> |
| [PolledTimer](GLOFC_Utils_PolledTimer 'GLOFC.Utils.PolledTimer') | A polled timer, handling as many timers as required.<br/>Used in GL Controls, and you must call PolledTimer.ProcessTimers() in your system tick to make the timers work.<br/> |
  
<a name='GLOFC_WaveFront'></a>
## GLOFC.WaveFront Namespace
These classes handle reading wavefront objects.  

| Classes | |
| :--- | :--- |
| [GLWaveformObject](GLOFC_WaveFront_GLWaveformObject 'GLOFC.WaveFront.GLWaveformObject') | Wavefront object, pointing to vertices (may be shared with other objects)  <br/>Indicies, and containing meta data like materials<br/> |
| [GLWaveformObjReader](GLOFC_WaveFront_GLWaveformObjReader 'GLOFC.WaveFront.GLWaveformObjReader') | Read text for a definition of a waveform object<br/> |
  
<a name='GLOFC_WinForm'></a>
## GLOFC.WinForm Namespace
This namespace contains a Winform implementation of OFC  

| Classes | |
| :--- | :--- |
| [GLControlKeyOverride](GLOFC_WinForm_GLControlKeyOverride 'GLOFC.WinForm.GLControlKeyOverride') | GLControl specialised to override key handling<br/> |
| [GLWinFormControl](GLOFC_WinForm_GLWinFormControl 'GLOFC.WinForm.GLWinFormControl') | A win form control version of GLWindowControl<br/>Runs a GLControl from OpenTK, and vectors the GLControl events thru the GLWindowControl standard event interfaces.<br/>Events from GLControl are translated into GLWindowControl events for dispatch.<br/> |
  
