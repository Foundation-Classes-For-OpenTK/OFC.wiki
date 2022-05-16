##### [GLOFC](Class-List 'GLOFC-Class-List')
#### Namespaces
<a name='GLOFC'></a>
***
### GLOFC Namespace
This namespace contains the base GL classes   
* The MatrixCalc, which can transform eye and lookat positions into projection and model transforms, and can handle screen co-ordinated, viewports.  
* Classes to handle mouse and keyboard events  
* Static classes to assist in using GL items such as vectors and matrices  
* Static classes to wrap GL functions in more friendly wrappers  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLHandledArgs](GLHandledArgs 'GLOFC.GLHandledArgs') | Handled args<br/> |
| [GLKeyEventArgs](GLKeyEventArgs 'GLOFC.GLKeyEventArgs') | Key arguments<br/> |
| [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc') | This class holds and computes the model and projection matrices, and the screen co-ord matrix<br/> |
| [GLMesh](GLMesh 'GLOFC.GLMesh') | Class holds a Mesh, consisting of vertices and indices<br/> |
| [GLMeshIndices](GLMeshIndices 'GLOFC.GLMeshIndices') | Class holds a list of Mesh Indices for Vertex, Textures and Normals<br/> |
| [GLMeshVertices](GLMeshVertices 'GLOFC.GLMeshVertices') | Class holds a mesh consisting of vertices, texture vertices, Normals<br/> |
| [GLMouseEventArgs](GLMouseEventArgs 'GLOFC.GLMouseEventArgs') | Mouse Event Args to program<br/> |
| [GLStatics](GLStatics 'GLOFC.GLStatics') | GL Statics functions are generic to GL as a whole (not specifically for GL4).  Most of these are used by the render state so you don't have to control them manually.<br/>Extensions and HasExtensions is useful to know if your GL has a specific GL extension.<br/>Check is used to verify GL is happy and can be sprinkled around your code to make sure nothing is wrong.<br/> |
| [GLStaticsMatrix4](GLStaticsMatrix4 'GLOFC.GLStaticsMatrix4') | Matrix 4 helpers<br/> |
| [GLStaticsVector2](GLStaticsVector2 'GLOFC.GLStaticsVector2') | Static helper functions for Vector2<br/> |
| [GLStaticsVector3](GLStaticsVector3 'GLOFC.GLStaticsVector3') | Static helper functions for Vector3<br/> |
| [GLStaticsVector4](GLStaticsVector4 'GLOFC.GLStaticsVector4') | Static helper functions for Vector4<br/> |

| Interfaces | |
| :--- | :--- |
| [GLWindowControl](GLWindowControl 'GLOFC.GLWindowControl') | This is the base interface which feed thru events from the window driving to consumers<br/>GLWinFormControl is based on it, and uses OpenTk.GLControl as the winforms control to receive all key/mouse events from<br/>GLControlDisplay is a class based on it so that it can dispatch events in the same way<br/> |
  
<a name='GLOFC_Controller'></a>
***
### GLOFC.Controller Namespace
This namespace contains the controller 3D classes which allow the lookat and eyeposition to be manipulated efficiently by keyboard and mouse  
* Controller3D (and the double version) are the top level 3D controller class and handles keyboard and mouse interactions  
* Controller3DBase is common between the float and double versions of the controller.  
* KeyboardMonitor remembers key presses.  
* PositionCamera (and the double version) holds the lookat position, camera position and camera direction, the zoom, and has slew functions to move around the world space  

***
# Classes
| Classes | |
| :--- | :--- |
| [Controller3D](Controller.Controller3D 'GLOFC.Controller.Controller3D') | Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.<br/>Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield <br/>Attaches to a GLWindowControl and hooks its events to provide control <br/> |
| [Controller3DBase](Controller.Controller3DBase 'GLOFC.Controller.Controller3DBase') | Base class for 3dControllers - handles mouse and keyboard <br/> |
| [Controller3Dd](Controller.Controller3Dd 'GLOFC.Controller.Controller3Dd') | Class brings together keyboard, mouse, posdir, zoom to provide a means to move thru the playfield and zoom.<br/>Handles keyboard actions and mouse actions to provide a nice method of controlling the 3d playfield <br/>Attaches to a GLWindowControl and hooks its events to provide control <br/> |
| [KeyboardMonitor](Controller.KeyboardMonitor 'GLOFC.Controller.KeyboardMonitor') | Keyboard monitor - used to track keypresses<br/> |
| [PositionCamera](Controller.PositionCamera 'GLOFC.Controller.PositionCamera') | Holds position (lookat, eye) and camera direction<br/> |
| [PositionCamerad](Controller.PositionCamerad 'GLOFC.Controller.PositionCamerad') | Holds position (lookat, eye) and camera direction<br/> |
  
<a name='GLOFC_GL4'></a>
***
### GLOFC.GL4 Namespace
This namespace contains the base GL4 classes which wrap the open GL elements.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GL4Statics](GL4.GL4Statics 'GLOFC.GL4.GL4Statics') | GL4 Statics functions are specific functions for GL4.  Some of these are used by the render state so you don't have to control them manually.<br/> |
| [GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock') | Atomic counter blocks. Blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer') | Local data block, writable in Vectors etc, supports std140 and std430<br/>            you can use Allocate then Fill direct<br/>            or you can use the GL Mapping function which maps the buffer into memory  |
| [GLComputeShaderList](GL4.GLComputeShaderList 'GLOFC.GL4.GLComputeShaderList') | A compute shader list. Use Run() to execute all compute shaders |
| [GLDataBlock](GL4.GLDataBlock 'GLOFC.GL4.GLDataBlock') | GLDataBlock extends a GLBuffer and allows it to bind to a binding index <br/> |
| [GLFenceSync](GL4.GLFenceSync 'GLOFC.GL4.GLFenceSync') | Fence Functions<br/> |
| [GLFrameBuffer](GL4.GLFrameBuffer 'GLOFC.GL4.GLFrameBuffer') | Frame Buffer object, for drawing into  |
| [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList') | This is a memory class in which you can register GL type items and it will manage them <br/>Items have names to find them again<br/> |
| [GLLayoutStandards](GL4.GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') | implements open GL standards on writing data to a GLBuffer.<br/>std140 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N. <br/>.. array alignment is vec4 for all, stride vec4.  <br/>.. mat4 alignment is vec4<br/>std430 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N. <br/>.. array alignment is same as scalar, stride is as per scalar<br/> |
| [GLMatrixCalcUniformBlock](GL4.GLMatrixCalcUniformBlock 'GLOFC.GL4.GLMatrixCalcUniformBlock') | Matrix uniform block stored into uniform buffer 0 (fixed). The uniform block is formatted as follows:<br/> |
| [GLMemoryBarrier](GL4.GLMemoryBarrier 'GLOFC.GL4.GLMemoryBarrier') | This class wraps GL memory barriers<br/> |
| [GLProgram](GL4.GLProgram 'GLOFC.GL4.GLProgram') | This is the base for all programs<br/>             programs hold GLShaders which are compiled and linked into the Program<br/>             Once linked, the program can execute the shaders<br/>             it holds one or more GLShaders (Vertex/ Geo/ Fragment etc)  |
| [GLRenderableItem](GL4.GLRenderableItem 'GLOFC.GL4.GLRenderableItem') | Standard renderable item supporting Instancing and draw count, vertex arrays, instance data, element indexes, indirect command buffers<br/>It has a primitive type for Render<br/>It may be associated with a RenderControl state, which is to be applied before executing. If this is null, then the render state is not changed.<br/>It is associated with an optional VertexArray which is bound using Bind()<br/>It is associated with an optional InstanceData which is instanced using Bind()<br/>It is associated with an optional ElementBuffer giving vertex indices for all vertex inputs - this then selects the draw type to use<br/>It is associated with an optional IndirectBuffer giving draw command groups - this then selected the draw type to use<br/>It is associated with an optional ParameterBuffer (4.6) giving draw data<br/>Renderable items are normally put into a GLRenderProgramSortedList by shader, but can be executed directly<br/>using Execute.  This is normally only done for renders which do not produce output but compute to a buffer.<br/>Supplied a large range of static creator functions which make a renderable item out of supplied vertex data<br/>We can draw either arrays (A); element index (E); indirect arrays (IA); indirect element index (IE)<br/>type is controlled by if ElementBuffer and/or IndirectBuffer is non null<br/> |
| [GLRenderBuffer](GL4.GLRenderBuffer 'GLOFC.GL4.GLRenderBuffer') | A render buffer can be used as a target for GLFrameBuffer instead of a texture |
| [GLRenderDataColor](GL4.GLRenderDataColor 'GLOFC.GL4.GLRenderDataColor') | Bind color data<br/> |
| [GLRenderDataTexture](GL4.GLRenderDataTexture 'GLOFC.GL4.GLRenderDataTexture') | Texture only bind<br/> |
| [GLRenderDataTranslationRotation](GL4.GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation') | Called per object, by the RenderableItem, to bind any data needed to place/rotate the object etc<br/>Translation,scaling and rotation of object, placed at 0,0,0, to position.<br/>optional Lookat to look at viewer<br/>optional texture bind<br/> |
| [GLRenderDataTranslationRotationColor](GL4.GLRenderDataTranslationRotationColor 'GLOFC.GL4.GLRenderDataTranslationRotationColor') | Rotation, Position, Scale plus Color data in ColorBind. Expands on GLRenderDataTranslationRotation<br/> |
| [GLRenderDataTranslationRotationTexture](GL4.GLRenderDataTranslationRotationTexture 'GLOFC.GL4.GLRenderDataTranslationRotationTexture') | Rotation/translation scale with texture bind. Expands on GLRenderDataTranslationRotation<br/> |
| [GLRenderDataWorldPositionColor](GL4.GLRenderDataWorldPositionColor 'GLOFC.GL4.GLRenderDataWorldPositionColor') | World Position and Color Index bind into one Vector4<br/> |
| [GLRenderProgramSortedList](GL4.GLRenderProgramSortedList 'GLOFC.GL4.GLRenderProgramSortedList') | This is a render list, holding a list of Shader programs<br/>Each shader program is associated with zero or more RenderableItems <br/>The shader calls Start() for each shader, then goes thru the render list (if it has one) , setting up the render control, then Binding and Rendering each item<br/>then it calls Finish() on the shader and moves onto the next one.<br/>Shaders are executed in the order added, and all renderable items below them are executed in order added to that shader (unless overriden by atend flag)<br/>You can decide to force the normal renderable items to be added to the end of the list (creating a duplicate shader at the end if required) instead of the first instance of the shader<br/>Compute shaders are always added onto the end the end of the shader list<br/>Operations added in a shader slot are always added onto the end the end of the shader list<br/>You can add an operation to the render list of a shader as well.<br/> |
| [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState') | Wraps the openGL main state variables in a class so they get selected correctly for each render.<br/>             An instance of this class is associated with each GLRenderableItem and with each IGLProgramShader. <br/>             You can select if render state is applied at the shader bind or at each renderable item bind.<br/>             |
| [GLScissors](GL4.GLScissors 'GLOFC.GL4.GLScissors') | Scissor control - use manually between render lists or use via operations<br/> |
| [GLShader](GL4.GLShader 'GLOFC.GL4.GLShader') | This is a GL shader object of type ShaderType.<br/> |
| [GLShaderLog](GL4.GLShaderLog 'GLOFC.GL4.GLShaderLog') | Shader log - use to control what happens if any shaders reports problems<br/>Accumulates shader reports, and allows control over assert<br/>Shader Source Log allows all shaders to write their shader text to a folder for analysis<br/> |
| [GLStencil](GL4.GLStencil 'GLOFC.GL4.GLStencil') | Stencil Control functions, for use manually or via Operations<br/>To draw, the stuff you want to keep use SetStencil() which fills up those pixels with 1 <br/>To mask the rest, use OnlyIfEqual(0) which will allow painting only if stencil pixels are 0 (the default)<br/>To only draw in the stencil area, use OnlyIfEqual(1)<br/> |
| [GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock') | Storage blocks - std140 and 430. Writable. Can perform Atomics.  Storage blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLTransformFeedback](GL4.GLTransformFeedback 'GLOFC.GL4.GLTransformFeedback') | Holds a transform feedback object and has statics for general TF operations<br/> |
| [GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock') | Uniform blocks - std140 only.  Blocks are global across shaders.  IDs really need to be unique or you will have to rebind <br/> |
| [GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray') | Vertex Array indicate binding of buffers to draws. Mapping is usually dealt with by GLRenderableItem static setup functions.<br/> |
| [GLVolumetricUniformBlock](GL4.GLVolumetricUniformBlock 'GLOFC.GL4.GLVolumetricUniformBlock') | Uniform block to store volumetric control information into<br/> |

| Interfaces | |
| :--- | :--- |
| [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader') | Pipeline Component Shader Interface. All pipeline components must come from this   |
| [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader') | Program Shader Interface  |
| [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem') | Renderable item interface |
| [IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData') | Renderable item data, called at binding point |
| [IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader') | Shader Interface. All shaders inherit from this  |
| [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture') | Texture interface  |
| [IGLVertexArray](GL4.IGLVertexArray 'GLOFC.GL4.IGLVertexArray') | Vertex Array Interface. To be attached to a renderableitem, vertex arrays need to be based on this  |
  
<a name='GLOFC_GL4_Bitmaps'></a>
***
### GLOFC.GL4.Bitmaps Namespace
This namespace contains classes which help throw multiple bitmaps efficently onto the screen, and manage their lifecycles  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLBitmaps](GL4.Bitmaps.GLBitmaps 'GLOFC.GL4.Bitmaps.GLBitmaps') | Class can hold varying number of bitmaps, all of the same size, each can be rotated/sized/lookat individually.<br/>can be alpha blended either by distance in or out. See GLPLVertexShaderQuadTextureWithMatrixTranslation<br/>You can delete by tag name or clear all<br/>you can add/remove by generation<br/>Holds as many text bitmaps as you need, it will grow to fit. It won't shrink, but it will reuse deleted slot.<br/> |
  
<a name='GLOFC_GL4_Buffers'></a>
***
### GLOFC.GL4.Buffers Namespace
This namespace contains various complex buffer objects which allow the GL buffers to the manipulated efficiently.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLMatrixBufferWithGenerations](GL4.Buffers.GLMatrixBufferWithGenerations 'GLOFC.GL4.Buffers.GLMatrixBufferWithGenerations') | Class holds a Buffer, filled with Matrices. Used normally by GLPLVertexShaderQuadTextureWithMatrixTranslation<br/>[0,3] = image index, [1,3] = ctrl word ( less than 0 not shown, 0++ ctrl as per GLPL)<br/>You can delete by tag name or clear all<br/>You can delete by generation<br/> |
| [GLObjectsWithLabels](GL4.Buffers.GLObjectsWithLabels 'GLOFC.GL4.Buffers.GLObjectsWithLabels') | Class holds a set of objects, with labels underneath them<br/>It uses a GLVertexBufferIndirect to hold a vertex buffer and indirect commands, with multiple textures supplied to the shader<br/>The object drawn is defined by its objectshader, and its model vertices are in objectbuffer (start of) of objectlength<br/>Object shader will get vertex attribute 0 = objectbuffer vector4s, and vertex 1 = worldpositions of items added (instance divided)<br/>use with text shader GLShaderPipeline(new GLPLVertexShaderQuadTextureWithMatrixTranslation(), new GLPLFragmentShaderTexture2DIndexedMulti(0,0,true, texunitspergroup));<br/>multiple textures can be bound to carry the text labels, the number given by textures, limited by opengl texture limit per fragment shader(GetMaxTextureDepth())<br/>that gives the number of objects that can be produced <br/> |
| [GLSetOfMatrixBufferWithGenerations](GL4.Buffers.GLSetOfMatrixBufferWithGenerations 'GLOFC.GL4.Buffers.GLSetOfMatrixBufferWithGenerations') | Class holds a set of GLMatrixBufferWithGenerations <br/>You can delete by tag name or clear all<br/>You can delete by generation<br/> |
| [GLSetOfObjectsWithLabels](GL4.Buffers.GLSetOfObjectsWithLabels 'GLOFC.GL4.Buffers.GLSetOfObjectsWithLabels') | Set of GLObjectWithLabels<br/>Add and remove blocks of tagged objects, will clean up empty OWL when required<br/> |
| [GLVertexBufferIndirect](GL4.Buffers.GLVertexBufferIndirect 'GLOFC.GL4.Buffers.GLVertexBufferIndirect') | Class holds a buffer for a vertex, and an set of indirect buffers, both have a defined size <br/>you can add updates to it and remove sections by index<br/> |
  
<a name='GLOFC_GL4_Controls'></a>
***
### GLOFC.GL4.Controls Namespace
This namespace contains a OFC User Interface which allows you to produce a UI for your GL program  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLAutoCheckBoxMenuItem](GL4.Controls.GLAutoCheckBoxMenuItem 'GLOFC.GL4.Controls.GLAutoCheckBoxMenuItem') | Auto check menu item for menu strips<br/> |
| [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') | Base class for all controls<br/> |
| [GLButton](GL4.Controls.GLButton 'GLOFC.GL4.Controls.GLButton') | Button control<br/> |
| [GLButtonBase](GL4.Controls.GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') | Base class for buttons and checkboxes<br/> |
| [GLButtonTextBase](GL4.Controls.GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') | Base class for text buttons and checkboxes<br/> |
| [GLCalendar](GL4.Controls.GLCalendar 'GLOFC.GL4.Controls.GLCalendar') | A calendar control, single date selection<br/> |
| [GLCheckBox](GL4.Controls.GLCheckBox 'GLOFC.GL4.Controls.GLCheckBox') | Check Box control<br/> |
| [GLCheckBoxBase](GL4.Controls.GLCheckBoxBase 'GLOFC.GL4.Controls.GLCheckBoxBase') | Base class for check boxes<br/> |
| [GLComboBox](GL4.Controls.GLComboBox 'GLOFC.GL4.Controls.GLComboBox') | Combo Box control<br/> |
| [GLContextMenu](GL4.Controls.GLContextMenu 'GLOFC.GL4.Controls.GLContextMenu') | Context Menu instance of GLMenuStrip<br/>Use Show() to make it visible and attach to parent.<br/> |
| [GLControlAnimateOpacity](GL4.Controls.GLControlAnimateOpacity 'GLOFC.GL4.Controls.GLControlAnimateOpacity') | Animator for Opacity. Top level controls only.<br/> |
| [GLControlAnimateScale](GL4.Controls.GLControlAnimateScale 'GLOFC.GL4.Controls.GLControlAnimateScale') | Animator for ScaleWindow. Top level controls only.<br/> |
| [GLControlAnimateSize](GL4.Controls.GLControlAnimateSize 'GLOFC.GL4.Controls.GLControlAnimateSize') | Animator for size<br/> |
| [GLControlAnimateTimeBase](GL4.Controls.GLControlAnimateTimeBase 'GLOFC.GL4.Controls.GLControlAnimateTimeBase') | Animation Time Base class to provide most of the animation control logic<br/> |
| [GLControlAnimateTranslate](GL4.Controls.GLControlAnimateTranslate 'GLOFC.GL4.Controls.GLControlAnimateTranslate') | Animator to move control<br/> |
| [GLControlDisplay](GL4.Controls.GLControlDisplay 'GLOFC.GL4.Controls.GLControlDisplay') | Control display is the top level windows covering the open gl surface<br/>Holds all other controls as children. See control examples for how to instance the class<br/> |
| [GLDataGridView](GL4.Controls.GLDataGridView 'GLOFC.GL4.Controls.GLDataGridView') | Data Grid View control<br/>Control does not support editing - viewing only.<br/> |
| [GLDataGridViewCellBase](GL4.Controls.GLDataGridViewCellBase 'GLOFC.GL4.Controls.GLDataGridViewCellBase') | Base class for various cell types<br/> |
| [GLDataGridViewCellButton](GL4.Controls.GLDataGridViewCellButton 'GLOFC.GL4.Controls.GLDataGridViewCellButton') | Data grid view cell with a button.<br/>Inherited from GLButton. Note most of the GLBaseControl functionality GLButton inherits is not applicable and should not be used.<br/>The mouse call backs are implemented (MouseClick etc)<br/> |
| [GLDataGridViewCellImage](GL4.Controls.GLDataGridViewCellImage 'GLOFC.GL4.Controls.GLDataGridViewCellImage') | Data grid view cell with image content<br/> |
| [GLDataGridViewCellStyle](GL4.Controls.GLDataGridViewCellStyle 'GLOFC.GL4.Controls.GLDataGridViewCellStyle') | Class to hold style of cells, either content, row or header cells.<br/>Styles are inherited in this manner:<br/>* Odd rows: GLDataGridView.DefaultCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style<br/>* Even rows: GLDataGridView.DefaultCellStyle - GLDataGridView.DefaultAltRowCellStyle  - GLDataGridViewRow.DefaultCellStyle - GLDataGridViewCell.Style<br/>* Column headers: GLDataGridView.DefaultColumnHeaderStyle - GLDataGridViewColumn.HeaderStyle<br/>* Row headers: GLDataGridView.DefaultRowHeaderStyle - GLDataGridViewRow.HeaderStyle<br/> |
| [GLDataGridViewCellText](GL4.Controls.GLDataGridViewCellText 'GLOFC.GL4.Controls.GLDataGridViewCellText') | Data grid view cell with text content<br/> |
| [GLDataGridViewColumn](GL4.Controls.GLDataGridViewColumn 'GLOFC.GL4.Controls.GLDataGridViewColumn') | Data Grid View column<br/> |
| [GLDataGridViewRow](GL4.Controls.GLDataGridViewRow 'GLOFC.GL4.Controls.GLDataGridViewRow') | Data Grid View Row<br/> |
| [GLDataGridViewSorts](GL4.Controls.GLDataGridViewSorts 'GLOFC.GL4.Controls.GLDataGridViewSorts') | Custom Sorts for data grid view<br/> |
| [GLDateTimePicker](GL4.Controls.GLDateTimePicker 'GLOFC.GL4.Controls.GLDateTimePicker') | A date time picker<br/> |
| [GLFlowLayoutPanel](GL4.Controls.GLFlowLayoutPanel 'GLOFC.GL4.Controls.GLFlowLayoutPanel') | Flow Layout panel<br/> |
| [GLForeDisplayBase](GL4.Controls.GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') | Base class for controls with Fore Color<br/> |
| [GLForeDisplayTextBase](GL4.Controls.GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') | Base class for controls with Fore Color and Text<br/> |
| [GLForm](GL4.Controls.GLForm 'GLOFC.GL4.Controls.GLForm') | A Form control<br/>Forms are usually placed below DisplayControl, but can act as movable controls inside other controls<br/> |
| [GLFormConfigurable](GL4.Controls.GLFormConfigurable 'GLOFC.GL4.Controls.GLFormConfigurable') | Configurable Form, allowing simple setup of a forms content.<br/>Forms are autosized to content. <br/>They default to not being resizable. For resizable forms, turn off AutoSize after adding the form to the parent, and set Resizable or Movable properties.<br/>They can have a entries with AnchorType=DialogButtonLine, which autoarranges the items along a dialog line at the bottom of all other content<br/> |
| [GLGroupBox](GL4.Controls.GLGroupBox 'GLOFC.GL4.Controls.GLGroupBox') | Group box panel control<br/> |
| [GLHorizontalScrollBar](GL4.Controls.GLHorizontalScrollBar 'GLOFC.GL4.Controls.GLHorizontalScrollBar') | Horizontal scroll bar<br/> |
| [GLImage](GL4.Controls.GLImage 'GLOFC.GL4.Controls.GLImage') | A Image control<br/> |
| [GLImageBase](GL4.Controls.GLImageBase 'GLOFC.GL4.Controls.GLImageBase') | Image Base class<br/> |
| [GLLabel](GL4.Controls.GLLabel 'GLOFC.GL4.Controls.GLLabel') | Label control<br/> |
| [GLListBox](GL4.Controls.GLListBox 'GLOFC.GL4.Controls.GLListBox') | List box control<br/> |
| [GLMenuItem](GL4.Controls.GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem') | Menu item for Menu strip control<br/> |
| [GLMenuStrip](GL4.Controls.GLMenuStrip 'GLOFC.GL4.Controls.GLMenuStrip') | A Horizonal or vertical menu strip<br/> |
| [GLMessageBox](GL4.Controls.GLMessageBox 'GLOFC.GL4.Controls.GLMessageBox') | Message box form<br/> |
| [GLMultiLineTextBox](GL4.Controls.GLMultiLineTextBox 'GLOFC.GL4.Controls.GLMultiLineTextBox') | Multi line text box control<br/> |
| [GLNumberBox&lt;T&gt;](GL4.Controls.GLNumberBox.T. 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;') | Text box for numbers control<br/> |
| [GLNumberBoxDouble](GL4.Controls.GLNumberBoxDouble 'GLOFC.GL4.Controls.GLNumberBoxDouble') | Number box for doubles<br/> |
| [GLNumberBoxFloat](GL4.Controls.GLNumberBoxFloat 'GLOFC.GL4.Controls.GLNumberBoxFloat') | 1<br/>            Number box for floats<br/>             |
| [GLNumberBoxLong](GL4.Controls.GLNumberBoxLong 'GLOFC.GL4.Controls.GLNumberBoxLong') | Number box for long<br/> |
| [GLPanel](GL4.Controls.GLPanel 'GLOFC.GL4.Controls.GLPanel') | Panel control. Used to encapsulate other controls inside it.<br/> |
| [GLScrollBar](GL4.Controls.GLScrollBar 'GLOFC.GL4.Controls.GLScrollBar') | Scroll bar control, horizontal or vertical<br/> |
| [GLScrollBarTheme](GL4.Controls.GLScrollBarTheme 'GLOFC.GL4.Controls.GLScrollBarTheme') | This is the themeing class for a scroll bar. One is attached to each scroll bar. It can be shared between multiple scroll bars on some controls.<br/> |
| [GLScrollPanel](GL4.Controls.GLScrollPanel 'GLOFC.GL4.Controls.GLScrollPanel') | Scroll panel control.<br/>Must not be a child of GLControlDisplay<br/> |
| [GLScrollPanelScrollBar](GL4.Controls.GLScrollPanelScrollBar 'GLOFC.GL4.Controls.GLScrollPanelScrollBar') | Panel with scroll bar<br/> |
| [GLSubmenuMenuItem](GL4.Controls.GLSubmenuMenuItem 'GLOFC.GL4.Controls.GLSubmenuMenuItem') | Sub Menu item for menu strips<br/> |
| [GLTabControl](GL4.Controls.GLTabControl 'GLOFC.GL4.Controls.GLTabControl') | Tab Control<br/> |
| [GLTableLayoutPanel](GL4.Controls.GLTableLayoutPanel 'GLOFC.GL4.Controls.GLTableLayoutPanel') | Table layout panel, using the Row and Column properties of controls to assign them to cells<br/> |
| [GLTabPage](GL4.Controls.GLTabPage 'GLOFC.GL4.Controls.GLTabPage') | Tab page Control<br/> |
| [GLTextBox](GL4.Controls.GLTextBox 'GLOFC.GL4.Controls.GLTextBox') | Text Box, a MultiLineTextBox with MultiLineMode turned off<br/> |
| [GLTextBoxAutoComplete](GL4.Controls.GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete') | A single line text box control with autocomplete<br/>Set InErrorCondition if required, next text entry will clear text box.<br/> |
| [GLToolTip](GL4.Controls.GLToolTip 'GLOFC.GL4.Controls.GLToolTip') | Tool tip class.<br/>If added to GLControlDisplay, and AutomaticDelay>0 it acts as a global tooltip and displays the tooltip of the current mouseover control<br/>If added to another form or AutomaticDelay = 0, its manual and you need to call Show() to display it and Hide() to remove it.<br/> |
| [GLUpDownControl](GL4.Controls.GLUpDownControl 'GLOFC.GL4.Controls.GLUpDownControl') | Up down control<br/> |
| [GLVerticalScrollBar](GL4.Controls.GLVerticalScrollBar 'GLOFC.GL4.Controls.GLVerticalScrollBar') | Vertical scroll bar<br/> |

| Interfaces | |
| :--- | :--- |
| [GLDataGridViewCell](GL4.Controls.GLDataGridViewCell 'GLOFC.GL4.Controls.GLDataGridViewCell') | Data grid view cell interface<br/> |
| [IGLControlAnimation](GL4.Controls.IGLControlAnimation 'GLOFC.GL4.Controls.IGLControlAnimation') | Interface for Animators<br/> |
  
<a name='GLOFC_GL4_Operations'></a>
***
### GLOFC.GL4.Operations Namespace
Operations are actions that can be inserted into the renderlist either as a shader (robjects.Add(new Operation()))  
or as a Renderable item (robject.Add(shader, new Operation()) ).  They can execute tasks  
such as clearing the depth buffer or controlling stencilling and will be executed in line with the renders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLOperationBeginConditionalRender](GL4.Operations.GLOperationBeginConditionalRender 'GLOFC.GL4.Operations.GLOperationBeginConditionalRender') | Begin condition render on objects in list<br/> |
| [GLOperationClearBuffer](GL4.Operations.GLOperationClearBuffer 'GLOFC.GL4.Operations.GLOperationClearBuffer') | Clear one or more buffers<br/> |
| [GLOperationClearDepthBuffer](GL4.Operations.GLOperationClearDepthBuffer 'GLOFC.GL4.Operations.GLOperationClearDepthBuffer') | Clear depth buffer operation<br/> |
| [GLOperationClearStencilBuffer](GL4.Operations.GLOperationClearStencilBuffer 'GLOFC.GL4.Operations.GLOperationClearStencilBuffer') | Clear stencil buffer<br/> |
| [GLOperationEndConditionalRender](GL4.Operations.GLOperationEndConditionalRender 'GLOFC.GL4.Operations.GLOperationEndConditionalRender') | End the condition render, pair with start the conditional render operation.<br/> |
| [GLOperationEndQuery](GL4.Operations.GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery') | End a query operation<br/> |
| [GLOperationEndQueryBuffer](GL4.Operations.GLOperationEndQueryBuffer 'GLOFC.GL4.Operations.GLOperationEndQueryBuffer') | Operation which unbinds the query buffer. Use if your writing the results of a query to a query buffer.<br/>must be called to clear the query binding after all conditional work has been done.<br/> |
| [GLOperationEndTransformFeedback](GL4.Operations.GLOperationEndTransformFeedback 'GLOFC.GL4.Operations.GLOperationEndTransformFeedback') | Object to end transform feedback set up by GLOperationTransformFeedback<br/> |
| [GLOperationFenceSync](GL4.Operations.GLOperationFenceSync 'GLOFC.GL4.Operations.GLOperationFenceSync') | Sync Operations<br/> |
| [GLOperationNull](GL4.Operations.GLOperationNull 'GLOFC.GL4.Operations.GLOperationNull') | Null operation, useful just to allow StartAction to be called at this point<br/> |
| [GLOperationQuery](GL4.Operations.GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery') | Query operation to begin a query<br/> |
| [GLOperationQueryTimeStamp](GL4.Operations.GLOperationQueryTimeStamp 'GLOFC.GL4.Operations.GLOperationQueryTimeStamp') | Query for returning timestamp from openGL<br/> |
| [GLOperationsBase](GL4.Operations.GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') | This is the base class for Operations.<br/>Classes derived from this use Execute(matrixcalc) to perform work at that point in the render<br/>As this inherits from both IGLRenderableItem and IGLProgramShader there many unused interfaces<br/> |
| [GLOperationScissors](GL4.Operations.GLOperationScissors 'GLOFC.GL4.Operations.GLOperationScissors') | Operations on Scissors.<br/> |
| [GLOperationScissorsOff](GL4.Operations.GLOperationScissorsOff 'GLOFC.GL4.Operations.GLOperationScissorsOff') | Turn off scissors<br/> |
| [GLOperationSetStencil](GL4.Operations.GLOperationSetStencil 'GLOFC.GL4.Operations.GLOperationSetStencil') | Quick stencil setup <br/> |
| [GLOperationStencilClear](GL4.Operations.GLOperationStencilClear 'GLOFC.GL4.Operations.GLOperationStencilClear') | Use to clear stencil<br/> |
| [GLOperationStencilOff](GL4.Operations.GLOperationStencilOff 'GLOFC.GL4.Operations.GLOperationStencilOff') | Use to turn stencilling off<br/> |
| [GLOperationStencilOnlyIf](GL4.Operations.GLOperationStencilOnlyIf 'GLOFC.GL4.Operations.GLOperationStencilOnlyIf') | Use after drawing, to set up next draw with stencil conditions, full control<br/> |
| [GLOperationStencilOnlyIfEqual](GL4.Operations.GLOperationStencilOnlyIfEqual 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfEqual') | Use after drawing, to set up next draw with stencil condition equal<br/> |
| [GLOperationStencilOnlyIfGreater](GL4.Operations.GLOperationStencilOnlyIfGreater 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfGreater') | Use after drawing, to set up next draw with stencil condition greater<br/> |
| [GLOperationStencilOnlyIfLess](GL4.Operations.GLOperationStencilOnlyIfLess 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfLess') | Use after drawing, to set up next draw with stencil condition less<br/> |
| [GLOperationTransformFeedback](GL4.Operations.GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback') | Operations for transform feedback<br/> |
  
<a name='GLOFC_GL4_Shaders'></a>
***
### GLOFC.GL4.Shaders Namespace
This namespace contains the four types of shaders base classes:  
* Compute shaders - all compute shaders inherit from this class  
* Pipeline - all pipeline component shaders are attached to this class to form a pipeline shader  
* ShaderPipelineComponentShaderBase - all pipeline shader components (vertex, fragment etc) inherit from this class so they can be inserted into the pipeline class  
* ShaderStandard - all standard shaders inherit from this class. Standard shaders are unitary and have all the shaders types inside them and are compiled as a whole.  
  
Also included is a set of GLSL functions, incorporated into your code using #include Shaders.Functions.funcfile.glsl, replace funcfile with:  
* colors.glsl : A set of color functions  
* distribution.glsl : Gaussian distributions  
* mat4.glsl : Matrix4 helpers  
* noise2.glsl : Noise functions Vector 2  
* noise3.glsl : Noise functions Vector 3  
* random.glsl : Random numbers  
* snoise3.glsl : Noise functions Vector 3  
* snoise4.glsl : Noise functions Vector 4  
* trig.glsl : Tri funcs  
* vec4.glsl : Vector4 helpers  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLShaderCompute](GL4.Shaders.GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute') | Compute Shader class. Inherit from this to make a compute shader <br/>You can either run it directly, or you can add it to a RenderableList to mix it with renderable items<br/> |
| [GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline') | Inherit from this to make a shader which uses a set of pipeline shaders (from ShaderPipelineShadersBase) to make up your whole shader<br/>A pipeline shader has a Start(), called by RenderableList when the shader is started. This calls all the Start() in each ShaderPipelineShaderBase<br/>StartAction, an optional hook to supply more start functionality<br/>A Finish() to clean up. This calls all the Finish() in each ShaderPipelineShaderBase<br/>FinishAction, an optional hook to supply more finish functionality<br/> |
| [GLShaderPipelineComponentShadersBase](GL4.Shaders.GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') | Base class for all pipeline shaders parts. Derive from this to create a pipeline shader<br/>Once compiled and linked these are added to a GLShaderPipeline to form a complete shader<br/> |
| [GLShaderStandard](GL4.Shaders.GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard') | Inherit from this if you have a shader which items makes its own set of vertext/fragment shaders all in one go, non pipelined<br/>A program shader has a Start(), called by RenderableList when the shader is started<br/>StartAction, an optional hook to supply more start functionality<br/>A Finish() to clean up<br/>FinishAction, an optional hook to supply more finish functionality<br/>You can use the CompileAndLink() function to quickly compile and link multiple shaders<br/> |
  
<a name='GLOFC_GL4_Shaders_Basic'></a>
***
### GLOFC.GL4.Shaders.Basic Namespace
This namespace contains complete basic shaders for:  
* color.  
* texture.  
* model and world translations.   
* Sinewave tesselations.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLColorShaderObjectTranslation](GL4.Shaders.Basic.GLColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLColorShaderObjectTranslation') | Translation shader with vertex colours<br/> |
| [GLColorShaderWorld](GL4.Shaders.Basic.GLColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLColorShaderWorld') | Fixed position shader with vertex colours<br/> |
| [GLFixedColorShaderObjectTranslation](GL4.Shaders.Basic.GLFixedColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderObjectTranslation') | Translation shader with vertex colours, fixed colour<br/> |
| [GLFixedColorShaderWorld](GL4.Shaders.Basic.GLFixedColorShaderWorld 'GLOFC.GL4.Shaders.Basic.GLFixedColorShaderWorld') | Fixed position shader with fixed colour<br/> |
| [GLMultipleTexturedBlended](GL4.Shaders.Basic.GLMultipleTexturedBlended 'GLOFC.GL4.Shaders.Basic.GLMultipleTexturedBlended') | Shader, allows blending of multiple images, and selection of image base through matrix/position<br/>instanced position.  Allows you to throw multiple blending differing images at random positions and common rotations.<br/> |
| [GLTesselationShaderSinewave](GL4.Shaders.Basic.GLTesselationShaderSinewave 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewave') | Shader, with tesselation, and Y change in amp using sin <br/> |
| [GLTesselationShaderSinewaveAutoscale](GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscale 'GLOFC.GL4.Shaders.Basic.GLTesselationShaderSinewaveAutoscale') | Shader, with tesselation, and Y change in amp using sin, autoscale <br/> |
| [GLTexturedShader2DBlendWorld](GL4.Shaders.Basic.GLTexturedShader2DBlendWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShader2DBlendWorld') | Texture, translation, 2d blend<br/> |
| [GLTexturedShaderObjectCommonTranslation](GL4.Shaders.Basic.GLTexturedShaderObjectCommonTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectCommonTranslation') | Texture, translation, common translation<br/> |
| [GLTexturedShaderObjectTranslation](GL4.Shaders.Basic.GLTexturedShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderObjectTranslation') | Texture, translation<br/> |
| [GLTexturedShaderWorld](GL4.Shaders.Basic.GLTexturedShaderWorld 'GLOFC.GL4.Shaders.Basic.GLTexturedShaderWorld') | Texture, world co-ords<br/> |
| [GLUniformColorShaderObjectTranslation](GL4.Shaders.Basic.GLUniformColorShaderObjectTranslation 'GLOFC.GL4.Shaders.Basic.GLUniformColorShaderObjectTranslation') | Translation shader with vertex colours, fixed colour<br/> |
  
<a name='GLOFC_GL4_Shaders_Compute'></a>
***
### GLOFC.GL4.Shaders.Compute Namespace
This namespace contains compute shaders  

***
# Classes
| Classes | |
| :--- | :--- |
| [ComputeShaderGaussian](GL4.Shaders.Compute.ComputeShaderGaussian 'GLOFC.GL4.Shaders.Compute.ComputeShaderGaussian') | Compute shader, 1D gaussian distribution, 8x8x8 multiple <br/> |
| [ComputeShaderNoise3D](GL4.Shaders.Compute.ComputeShaderNoise3D 'GLOFC.GL4.Shaders.Compute.ComputeShaderNoise3D') | Compute shader, 3d noise, 8x8x8 multiple<br/> |
  
<a name='GLOFC_GL4_Shaders_Fragment'></a>
***
### GLOFC.GL4.Shaders.Fragment Namespace
This namespace contains pipeline fragment shaders.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLFragmentIDShaderColor](GL4.Shaders.Fragment.GLPLFragmentIDShaderColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentIDShaderColor') | Shader, Fixed shader of one of six colours based on primitive ID, selectable divisor, mostly for testing<br/> |
| [GLPLFragmentShaderBindlessTexture](GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderBindlessTexture') | Pipeline shader, texture shader,<br/>renders an texture ARB dependent either on primitive number/2 (so to be used with a triangle strip) or image id in location 2<br/>With alphablending and discard if transparent<br/> |
| [GLPLFragmentShaderFixedColor](GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderFixedColor') | Pipeline shader, Fixed Colour fragment shader<br/> |
| [GLPLFragmentShaderTexture](GL4.Shaders.Fragment.GLPLFragmentShaderTexture 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture') | Shader for a 2D texture bound with 2D vertexes<br/> |
| [GLPLFragmentShaderTexture2DBlend](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DBlend') | Shader, 2d texture array (0,1), 2d co-ords, with blend between them via a uniform<br/> |
| [GLPLFragmentShaderTexture2DDiscard](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DDiscard') | Shader for a 2D array texture with discard<br/> |
| [GLPLFragmentShaderTexture2DIndexed](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexed') | Shader for a 2D Array texture bound using instance to pick between them. Use with GLVertexShaderTextureMatrixTransform<br/>discard if alpha is too small or replace with colour<br/> |
| [GLPLFragmentShaderTexture2DIndexMulti](GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTexture2DIndexMulti') | Shader for an array of 2D Array textures. vs_instance input is used to pick array and 2d depth image<br/>Discard if small alpha, use with GLVertexShaderTextureMatrixTransform<br/> |
| [GLPLFragmentShaderTextureOffset](GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureOffset') | Shader for a 2D texture bound with a variable texture offset<br/> |
| [GLPLFragmentShaderTextureTriStrip](GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStrip') | Shader, Co-ords are from a triangle strip, with a vertexid which must be modulo 4 aligned for the first primitive. <br/>vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)<br/> |
| [GLPLFragmentShaderTextureTriStripColorReplace](GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderTextureTriStripColorReplace') | Shader, Triangle strip co-ords, vertexid which must be modulo 4 aligned<br/>vertexid allows the shader to adjust to the front/back nature of the auto coords fed to it (00 01 10 11 .. 00 01 10 11)<br/>With colour replace, and eye distance option to set all pixels to color replace<br/> |
| [GLPLFragmentShaderUniformColor](GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderUniformColor') | Pipeline shader, uniform decides colour, use GLRenderDataTranslationRotationColour or similar to set the uniform on a per draw basis<br/> |
| [GLPLFragmentShaderVSColor](GL4.Shaders.Fragment.GLPLFragmentShaderVSColor 'GLOFC.GL4.Shaders.Fragment.GLPLFragmentShaderVSColor') | Vertex shader colour pass to it <br/> |
  
<a name='GLOFC_GL4_Shaders_Geo'></a>
***
### GLOFC.GL4.Shaders.Geo Namespace
This namespace contains pipeline geo shaders.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLGeoShaderFindTriangles](GL4.Shaders.Geo.GLPLGeoShaderFindTriangles 'GLOFC.GL4.Shaders.Geo.GLPLGeoShaderFindTriangles') | Geo shader, find triangle under cursor. Combine with your chosen vertex shader feeding in ProjectionModelMatrix values<br/>using a RenderableItem. Call SetScreenCoords before render executes <br/> |
  
<a name='GLOFC_GL4_Shaders_Sprites'></a>
***
### GLOFC.GL4.Shaders.Sprites Namespace
This namespace contains sprite shaders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPointSpriteShader](GL4.Shaders.Sprites.GLPointSpriteShader 'GLOFC.GL4.Shaders.Sprites.GLPointSpriteShader') | Point sprite shader based on eye position vs sprite position.  Needs point sprite on and program point size <br/> |
  
<a name='GLOFC_GL4_Shaders_Stars'></a>
***
### GLOFC.GL4.Shaders.Stars Namespace
This namespace contains shaders for star textures and corona  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLStarSurfaceFragmentShader](GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader 'GLOFC.GL4.Shaders.Stars.GLPLStarSurfaceFragmentShader') | Star surface shader<br/> |
| [GLShaderStarCorona](GL4.Shaders.Stars.GLShaderStarCorona 'GLOFC.GL4.Shaders.Stars.GLShaderStarCorona') | Star Corona shader<br/> |
  
<a name='GLOFC_GL4_Shaders_Tesselation'></a>
***
### GLOFC.GL4.Shaders.Tesselation Namespace
This namespace contains pipeline tesselation shaders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLTesselationControl](GL4.Shaders.Tesselation.GLPLTesselationControl 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationControl') | Shader, Tesselation , select tess level<br/> |
| [GLPLTesselationEvaluateSinewave](GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave 'GLOFC.GL4.Shaders.Tesselation.GLPLTesselationEvaluateSinewave') | Shader, Tesselation Evaluation, with sinewave<br/> |
  
<a name='GLOFC_GL4_Shaders_Vertex'></a>
***
### GLOFC.GL4.Shaders.Vertex Namespace
This namespace contains pipeline vertex shaders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLVertexScaleLookat](GL4.Shaders.Vertex.GLPLVertexScaleLookat 'GLOFC.GL4.Shaders.Vertex.GLPLVertexScaleLookat') | Vertex look at with autoscale, optional uniform common transform, optional generate world pos<br/>output is either model scaled + worldpos, for use by a tes shader<br/>or projectionmodelmatrix * (model+worldpos) for use directly by a frag shader<br/> |
| [GLPLVertexShaderColorModelObjectTranslation](GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorModelObjectTranslation') | Shader, Translation, Colour, Modelpos, transform<br/> |
| [GLPLVertexShaderColorWorldCoord](GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderColorWorldCoord') | Shader with colour input<br/> |
| [GLPLVertexShaderMatrixQuadTexture](GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixQuadTexture') | Shader for Quads (no model position in, autogenerated model and texture co-ords). Compatibility mode only<br/>Matrix per Quad, controlling position, rotation, autoscaling, image selection, auto rotation<br/> |
| [GLPLVertexShaderMatrixTriStripTexture](GL4.Shaders.Vertex.GLPLVertexShaderMatrixTriStripTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderMatrixTriStripTexture') | Shader for TriStrip (no model position in, autogenerated model and texture co-ords)<br/>Matrix per point, controlling position, rotation, autoscaling, image selection, auto rotation<br/> |
| [GLPLVertexShaderModelCommonObjectColor](GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCommonObjectColor') | Shader, Translation, Color, Common transform, Object transform<br/> |
| [GLPLVertexShaderModelCoordWorldAutoscale](GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelCoordWorldAutoscale') | Pipeline shader, Common Model Translation, Seperate World pos, transform, autoscaling of model due to eyedistance<br/>colour is given by an array of basecolours, and the world position.W selectes the base colour<br/> |
| [GLPLVertexShaderModelMatrix](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrix') | Shader, Common Model Translation, Seperate World pos as a matrix, transform of model, common worldpos offset from matrix<br/>base colour taken from transform for colour shader<br/> |
| [GLPLVertexShaderModelMatrixColor](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixColor') | Shader, Matrix Translation, instanced ID colour<br/> |
| [GLPLVertexShaderModelMatrixTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelMatrixTexture') | Shader, Translation, Texture, autoscale and with matrix controlling rotation, position<br/>image scaling with min/max per object<br/> |
| [GLPLVertexShaderModelObjectTranslation](GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelObjectTranslation') | Shader, Translation, Modelpos, transform<br/> |
| [GLPLVertexShaderModelTextureTranslation](GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTextureTranslation') | Shader, Translation, Texture, Modelpos, transform<br/> |
| [GLPLVertexShaderModelTranslationTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelTranslationTexture') | Shader, Translation, Texture, Common transform, Object transform, Auto Scale<br/>uniform 22 should be supplied via RenderItemData<br/> |
| [GLPLVertexShaderModelWorldTexture](GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldTexture') | Shader, Common Model Translation, Seperate World pos, transform<br/> |
| [GLPLVertexShaderModelWorldUniform](GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderModelWorldUniform') | Shader, Model co-ords with uniform 22 being set up by render list with world offset<br/>colour is given by an array of basecolours, and the world position.W selectes the base colour<br/> |
| [GLPLVertexShaderScreenTexture](GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderScreenTexture') | Shader, Texture, real screen coords (0-glcontrol.Width,0-glcontrol.height, 0,0 at top left)<br/>      |
| [GLPLVertexShaderViewSpace](GL4.Shaders.Vertex.GLPLVertexShaderViewSpace 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderViewSpace') | Shader, Vertex have already been modelview transformed. Perform projection view. Co-ords are in model view values<br/> |
| [GLPLVertexShaderWorldCoord](GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldCoord') | Shader, No extra translation, direct move, but with posibility of using external Y<br/> |
| [GLPLVertexShaderWorldPalletColor](GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldPalletColor') | Shader Colours<br/> |
| [GLPLVertexShaderWorldTexture](GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTexture') | Shader, Texture, Modelpos, transform<br/> |
| [GLPLVertexShaderWorldTextureTriStrip](GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStrip') | Pipeline shader, Texture, Worldpos, Tri Strips, with color feed<br/> |
| [GLPLVertexShaderWorldTextureTriStripNorm](GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStripNorm 'GLOFC.GL4.Shaders.Vertex.GLPLVertexShaderWorldTextureTriStripNorm') | Pipeline shader, Texture, Worldpos with normals, Tri Strips, with color feed, Autoscaling<br/> |
  
<a name='GLOFC_GL4_Shaders_Volumetric'></a>
***
### GLOFC.GL4.Shaders.Volumetric Namespace
This namespace contains pipeline volumentic shaders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLPLGeometricShaderVolumetric](GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLGeometricShaderVolumetric') | Geometric shader for volumetric shading<br/>Requires:<br/>    No vertex gl_position is fed in<br/>    Location 0: Instance count from vertex shader is used<br/>    uniform buffer: Volumetric info containing the point block and slice information - see shader<br/> |
| [GLPLVertexShaderVolumetric](GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric 'GLOFC.GL4.Shaders.Volumetric.GLPLVertexShaderVolumetric') | Vertex shader for volumetric shading.  <br/> |
  
<a name='GLOFC_GL4_ShapeFactory'></a>
***
### GLOFC.GL4.ShapeFactory Namespace
These factory classes allow you to create some common shapes for use in drawing  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLCubeObjectFactory](GL4.ShapeFactory.GLCubeObjectFactory 'GLOFC.GL4.ShapeFactory.GLCubeObjectFactory') | Shape factory for cubes<br/> |
| [GLCylinderObjectFactory](GL4.ShapeFactory.GLCylinderObjectFactory 'GLOFC.GL4.ShapeFactory.GLCylinderObjectFactory') | Shape factory for cylinders<br/> |
| [GLPointsFactory](GL4.ShapeFactory.GLPointsFactory 'GLOFC.GL4.ShapeFactory.GLPointsFactory') | Shape factory for Points<br/> |
| [GLShapeObjectFactory](GL4.ShapeFactory.GLShapeObjectFactory 'GLOFC.GL4.ShapeFactory.GLShapeObjectFactory') | Shade factory for lines<br/> |
| [GLSphereObjectFactory](GL4.ShapeFactory.GLSphereObjectFactory 'GLOFC.GL4.ShapeFactory.GLSphereObjectFactory') | Shape factory for spheres<br/> |
| [GLTapeNormalObjectFactory](GL4.ShapeFactory.GLTapeNormalObjectFactory 'GLOFC.GL4.ShapeFactory.GLTapeNormalObjectFactory') | Shape factor for tapes<br/> |
| [GLTapeObjectFactory](GL4.ShapeFactory.GLTapeObjectFactory 'GLOFC.GL4.ShapeFactory.GLTapeObjectFactory') | Shape factor for tapes<br/> |
  
<a name='GLOFC_GL4_Textures'></a>
***
### GLOFC.GL4.Textures Namespace
These classes handle textures  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLBindlessTextureHandleBlock](GL4.Textures.GLBindlessTextureHandleBlock 'GLOFC.GL4.Textures.GLBindlessTextureHandleBlock') | A bindless texture buffer<br/>This is a Data Block (a Buffer) with ArbID handles in it.<br/> |
| [GLTexture1D](GL4.Textures.GLTexture1D 'GLOFC.GL4.Textures.GLTexture1D') | 1 Dimensional texture<br/> |
| [GLTexture1DArray](GL4.Textures.GLTexture1DArray 'GLOFC.GL4.Textures.GLTexture1DArray') | 1 Dimensional array texture. <br/> |
| [GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D') | 2 Dimensional texture<br/> |
| [GLTexture2DArray](GL4.Textures.GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray') | 2 Dimensional array texture. 2d arrays do not interpolate between z pixels, unlike 3d textures<br/> |
| [GLTexture3D](GL4.Textures.GLTexture3D 'GLOFC.GL4.Textures.GLTexture3D') | 3 Dimensional array texture. 3d arrays interpolate between z pixels<br/> |
| [GLTextureBase](GL4.Textures.GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase') | Base class for all texture types. Abstract class so cannot be instanced itself.<br/> |
  
<a name='GLOFC_GL4_Wavefront'></a>
***
### GLOFC.GL4.Wavefront Namespace
These classes handle taking wavefront objects and generating GL4 renders  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLWavefrontObjCreator](GL4.Wavefront.GLWavefrontObjCreator 'GLOFC.GL4.Wavefront.GLWavefrontObjCreator') | This class takes a list of waveform objects, and creates shaders/renderable items to represent them, adding them<br/>to the GLItemsList and GLRenderProgramSortedList.<br/> |
  
<a name='GLOFC_Utils'></a>
***
### GLOFC.Utils Namespace
Set of utilities for use by OFC and exposed for use by implementors  

***
# Classes
| Classes | |
| :--- | :--- |
| [BitMapHelpers](Utils.BitMapHelpers 'GLOFC.Utils.BitMapHelpers') | Static Class to help draw bitmaps<br/> |
| [ObjectExtensionsColors](Utils.ObjectExtensionsColors 'GLOFC.Utils.ObjectExtensionsColors') | Static extensions for helping with Color<br/> |
| [PolledTimer](Utils.PolledTimer 'GLOFC.Utils.PolledTimer') | A polled timer, handling as many timers as required.<br/>Used in GL Controls, and you must call PolledTimer.ProcessTimers() in your system tick to make the timers work.<br/> |
  
<a name='GLOFC_WaveFront'></a>
***
### GLOFC.WaveFront Namespace
These classes handle reading wavefront objects.  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLWaveformObject](WaveFront.GLWaveformObject 'GLOFC.WaveFront.GLWaveformObject') | Wavefront object, pointing to vertices (may be shared with other objects)  <br/>Indicies, and containing meta data like materials<br/> |
| [GLWaveformObjReader](WaveFront.GLWaveformObjReader 'GLOFC.WaveFront.GLWaveformObjReader') | Read text for a definition of a waveform object<br/> |
  
<a name='GLOFC_WinForm'></a>
***
### GLOFC.WinForm Namespace
This namespace contains a Winform implementation of OFC  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLControlKeyOverride](WinForm.GLControlKeyOverride 'GLOFC.WinForm.GLControlKeyOverride') | GLControl specialised to override key handling<br/> |
| [GLWinFormControl](WinForm.GLWinFormControl 'GLOFC.WinForm.GLWinFormControl') | A win form control version of GLWindowControl<br/>Runs a GLControl from OpenTK, and vectors the GLControl events thru the GLWindowControl standard event interfaces.<br/>Events from GLControl are translated into GLWindowControl events for dispatch.<br/> |
  
