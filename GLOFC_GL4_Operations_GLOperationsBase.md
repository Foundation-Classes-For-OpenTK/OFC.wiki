#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationsBase Class
This is the base class for Operations.  
Classes derived from this use Execute(matrixcalc) to perform work at that point in the render  
As this inherits from both IGLRenderableItem and IGLProgramShader there many unused interfaces  
```csharp
public abstract class GLOperationsBase :
GLOFC.GL4.IGLRenderableItem,
GLOFC.GL4.IGLProgramShader,
GLOFC.GL4.IGLShader,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLOperationsBase  

Derived  
&#8627; [GLOperationBeginConditionalRender](GLOFC_GL4_Operations_GLOperationBeginConditionalRender 'GLOFC.GL4.Operations.GLOperationBeginConditionalRender')  
&#8627; [GLOperationClearBuffer](GLOFC_GL4_Operations_GLOperationClearBuffer 'GLOFC.GL4.Operations.GLOperationClearBuffer')  
&#8627; [GLOperationClearDepthBuffer](GLOFC_GL4_Operations_GLOperationClearDepthBuffer 'GLOFC.GL4.Operations.GLOperationClearDepthBuffer')  
&#8627; [GLOperationClearStencilBuffer](GLOFC_GL4_Operations_GLOperationClearStencilBuffer 'GLOFC.GL4.Operations.GLOperationClearStencilBuffer')  
&#8627; [GLOperationEndConditionalRender](GLOFC_GL4_Operations_GLOperationEndConditionalRender 'GLOFC.GL4.Operations.GLOperationEndConditionalRender')  
&#8627; [GLOperationEndQuery](GLOFC_GL4_Operations_GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')  
&#8627; [GLOperationEndQueryBuffer](GLOFC_GL4_Operations_GLOperationEndQueryBuffer 'GLOFC.GL4.Operations.GLOperationEndQueryBuffer')  
&#8627; [GLOperationEndTransformFeedback](GLOFC_GL4_Operations_GLOperationEndTransformFeedback 'GLOFC.GL4.Operations.GLOperationEndTransformFeedback')  
&#8627; [GLOperationFenceSync](GLOFC_GL4_Operations_GLOperationFenceSync 'GLOFC.GL4.Operations.GLOperationFenceSync')  
&#8627; [GLOperationNull](GLOFC_GL4_Operations_GLOperationNull 'GLOFC.GL4.Operations.GLOperationNull')  
&#8627; [GLOperationQuery](GLOFC_GL4_Operations_GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')  
&#8627; [GLOperationQueryTimeStamp](GLOFC_GL4_Operations_GLOperationQueryTimeStamp 'GLOFC.GL4.Operations.GLOperationQueryTimeStamp')  
&#8627; [GLOperationScissors](GLOFC_GL4_Operations_GLOperationScissors 'GLOFC.GL4.Operations.GLOperationScissors')  
&#8627; [GLOperationScissorsOff](GLOFC_GL4_Operations_GLOperationScissorsOff 'GLOFC.GL4.Operations.GLOperationScissorsOff')  
&#8627; [GLOperationSetStencil](GLOFC_GL4_Operations_GLOperationSetStencil 'GLOFC.GL4.Operations.GLOperationSetStencil')  
&#8627; [GLOperationStencilClear](GLOFC_GL4_Operations_GLOperationStencilClear 'GLOFC.GL4.Operations.GLOperationStencilClear')  
&#8627; [GLOperationStencilOff](GLOFC_GL4_Operations_GLOperationStencilOff 'GLOFC.GL4.Operations.GLOperationStencilOff')  
&#8627; [GLOperationStencilOnlyIf](GLOFC_GL4_Operations_GLOperationStencilOnlyIf 'GLOFC.GL4.Operations.GLOperationStencilOnlyIf')  
&#8627; [GLOperationStencilOnlyIfEqual](GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfEqual')  
&#8627; [GLOperationStencilOnlyIfGreater](GLOFC_GL4_Operations_GLOperationStencilOnlyIfGreater 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfGreater')  
&#8627; [GLOperationStencilOnlyIfLess](GLOFC_GL4_Operations_GLOperationStencilOnlyIfLess 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfLess')  
&#8627; [GLOperationTransformFeedback](GLOFC_GL4_Operations_GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback')  

Implements [IGLRenderableItem](GLOFC_GL4_IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem'), [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationsBase_GLOperationsBase()'></a>
## GLOperationsBase.GLOperationsBase() Constructor
Construct an empty operation 
```csharp
public GLOperationsBase();
```
  
### Properties
<a name='GLOFC_GL4_Operations_GLOperationsBase_DrawCount'></a>
## GLOperationsBase.DrawCount Property
Inherited, Not Applicable to this class 
```csharp
public int DrawCount { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [DrawCount](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_DrawCount 'GLOFC.GL4.IGLRenderableItem.DrawCount')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Enable'></a>
## GLOperationsBase.Enable Property
Set to enable or disable this operation when inside a queue (same as Visible)
```csharp
public bool Enable { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_FinishAction'></a>
## GLOperationsBase.FinishAction Property
Called after the operation has executed 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Id'></a>
## GLOperationsBase.Id Property
ID, if applicable to operation 
```csharp
public int Id { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_InstanceCount'></a>
## GLOperationsBase.InstanceCount Property
Inherited, Not Applicable to this class 
```csharp
public int InstanceCount { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [InstanceCount](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_InstanceCount 'GLOFC.GL4.IGLRenderableItem.InstanceCount')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Name'></a>
## GLOperationsBase.Name Property
Name - fixed as Operation 
```csharp
public string Name { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_RenderData'></a>
## GLOperationsBase.RenderData Property
Inherited, Not Applicable to this class 
```csharp
public GLOFC.GL4.IGLRenderItemData RenderData { get; set; }
```
#### Property Value
[IGLRenderItemData](GLOFC_GL4_IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')

Implements [RenderData](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_RenderData 'GLOFC.GL4.IGLRenderableItem.RenderData')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_RenderState'></a>
## GLOperationsBase.RenderState Property
Inherited, Not Applicable to this class 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
#### Property Value
[GLRenderState](GLOFC_GL4_GLRenderState 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_RenderState 'GLOFC.GL4.IGLRenderableItem.RenderState')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_StartAction'></a>
## GLOperationsBase.StartAction Property
Called before the operation is about to execute 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Visible'></a>
## GLOperationsBase.Visible Property
Set to enable or disable this operation when inside a queue (same as Enable)
```csharp
public bool Visible { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Visible](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_Visible 'GLOFC.GL4.IGLRenderableItem.Visible')  
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
## GLOperationsBase.Bind(GLRenderState, IGLProgramShader, GLMatrixCalc) Method
Called when operation is attached as a renderable item, execute StartAction and operation
```csharp
public void Bind(GLOFC.GL4.GLRenderState currentstate, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_currentstate'></a>
`currentstate` [GLRenderState](GLOFC_GL4_GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(GLRenderState, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderableItem.Bind(GLOFC.GL4.GLRenderState, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Dispose()'></a>
## GLOperationsBase.Dispose() Method
No action in this class 
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationsBase.Execute(GLMatrixCalc) Method
Defined by specific operation to execute the operation
```csharp
public abstract void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Finish()'></a>
## GLOperationsBase.Finish() Method
Called, no action 
```csharp
public void Finish();
```

Implements [Finish()](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLOperationsBase.GetBinary(BinaryFormat) Method
Not applicable to this class 
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
#### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_()'></a>
## GLOperationsBase.GetShader&lt;T&gt;() Method
Not applicable to this class 
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
#### Type parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_()_T'></a>
`T`  
  
#### Returns
[T](GLOFC_GL4_Operations_GLOperationsBase#GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_()_T 'GLOFC.GL4.Operations.GLOperationsBase.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader_T_() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
## GLOperationsBase.GetShader&lt;T&gt;(ShaderType) Method
Not applicable to this class 
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
#### Type parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
#### Returns
[T](GLOFC_GL4_Operations_GLOperationsBase#GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T 'GLOFC.GL4.Operations.GLOperationsBase.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
## GLOperationsBase.GetShader(ShaderType) Method
Not applicable to this class 
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType t);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
#### Returns
[IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_GetShader(OpenTK_Graphics_OpenGL4_ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
## GLOperationsBase.Load(byte[], BinaryFormat) Method
Not applicable to this class 
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Render()'></a>
## GLOperationsBase.Render() Method
Called when operation is attached as a renderable item, no action
```csharp
public void Render();
```

Implements [Render()](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_Render() 'GLOFC.GL4.IGLRenderableItem.Render()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Start(GLOFC_GLMatrixCalc)'></a>
## GLOperationsBase.Start(GLMatrixCalc) Method
Called when operation is attached as a shader
```csharp
public void Start(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC_GL4_IGLShader#GLOFC_GL4_IGLShader_Start(GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
