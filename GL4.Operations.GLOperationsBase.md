##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](Class-List#GLOFC.GL4.Operations 'GLOFC.GL4.Operations')
***
### GLOperationsBase Class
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
&#8627; [GLOperationBeginConditionalRender](GL4.Operations.GLOperationBeginConditionalRender 'GLOFC.GL4.Operations.GLOperationBeginConditionalRender')  
&#8627; [GLOperationClearBuffer](GL4.Operations.GLOperationClearBuffer 'GLOFC.GL4.Operations.GLOperationClearBuffer')  
&#8627; [GLOperationClearDepthBuffer](GL4.Operations.GLOperationClearDepthBuffer 'GLOFC.GL4.Operations.GLOperationClearDepthBuffer')  
&#8627; [GLOperationClearStencilBuffer](GL4.Operations.GLOperationClearStencilBuffer 'GLOFC.GL4.Operations.GLOperationClearStencilBuffer')  
&#8627; [GLOperationEndConditionalRender](GL4.Operations.GLOperationEndConditionalRender 'GLOFC.GL4.Operations.GLOperationEndConditionalRender')  
&#8627; [GLOperationEndQuery](GL4.Operations.GLOperationEndQuery 'GLOFC.GL4.Operations.GLOperationEndQuery')  
&#8627; [GLOperationEndQueryBuffer](GL4.Operations.GLOperationEndQueryBuffer 'GLOFC.GL4.Operations.GLOperationEndQueryBuffer')  
&#8627; [GLOperationEndTransformFeedback](GL4.Operations.GLOperationEndTransformFeedback 'GLOFC.GL4.Operations.GLOperationEndTransformFeedback')  
&#8627; [GLOperationFenceSync](GL4.Operations.GLOperationFenceSync 'GLOFC.GL4.Operations.GLOperationFenceSync')  
&#8627; [GLOperationNull](GL4.Operations.GLOperationNull 'GLOFC.GL4.Operations.GLOperationNull')  
&#8627; [GLOperationQuery](GL4.Operations.GLOperationQuery 'GLOFC.GL4.Operations.GLOperationQuery')  
&#8627; [GLOperationQueryTimeStamp](GL4.Operations.GLOperationQueryTimeStamp 'GLOFC.GL4.Operations.GLOperationQueryTimeStamp')  
&#8627; [GLOperationScissors](GL4.Operations.GLOperationScissors 'GLOFC.GL4.Operations.GLOperationScissors')  
&#8627; [GLOperationScissorsOff](GL4.Operations.GLOperationScissorsOff 'GLOFC.GL4.Operations.GLOperationScissorsOff')  
&#8627; [GLOperationSetStencil](GL4.Operations.GLOperationSetStencil 'GLOFC.GL4.Operations.GLOperationSetStencil')  
&#8627; [GLOperationStencilClear](GL4.Operations.GLOperationStencilClear 'GLOFC.GL4.Operations.GLOperationStencilClear')  
&#8627; [GLOperationStencilOff](GL4.Operations.GLOperationStencilOff 'GLOFC.GL4.Operations.GLOperationStencilOff')  
&#8627; [GLOperationStencilOnlyIf](GL4.Operations.GLOperationStencilOnlyIf 'GLOFC.GL4.Operations.GLOperationStencilOnlyIf')  
&#8627; [GLOperationStencilOnlyIfEqual](GL4.Operations.GLOperationStencilOnlyIfEqual 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfEqual')  
&#8627; [GLOperationStencilOnlyIfGreater](GL4.Operations.GLOperationStencilOnlyIfGreater 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfGreater')  
&#8627; [GLOperationStencilOnlyIfLess](GL4.Operations.GLOperationStencilOnlyIfLess 'GLOFC.GL4.Operations.GLOperationStencilOnlyIfLess')  
&#8627; [GLOperationTransformFeedback](GL4.Operations.GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback')  

Implements [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem'), [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader'), [IGLShader](GLOFC_GL4_IGLShader 'GLOFC.GL4.IGLShader'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationsBase_GLOperationsBase()'></a>
***
### GLOperationsBase.GLOperationsBase() Constructor
Construct an empty operation 
```csharp
public GLOperationsBase();
```
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationsBase_Compiled'></a>
***
### GLOperationsBase.Compiled Property
Is it successfully compiled
```csharp
public bool Compiled { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Compiled](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Compiled 'GLOFC.GL4.IGLProgramShader.Compiled')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_DrawCount'></a>
***
### GLOperationsBase.DrawCount Property
Inherited, Not Applicable to this class 
```csharp
public int DrawCount { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [DrawCount](GL4.IGLRenderableItem#GLOFC.GL4.IGLRenderableItem.DrawCount 'GLOFC.GL4.IGLRenderableItem.DrawCount')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Enable'></a>
***
### GLOperationsBase.Enable Property
Set to enable or disable this operation when inside a queue (same as Visible)
```csharp
public bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Enable](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Enable 'GLOFC.GL4.IGLProgramShader.Enable')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_FinishAction'></a>
***
### GLOperationsBase.FinishAction Property
Called after the operation has executed 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')

Implements [FinishAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.FinishAction 'GLOFC.GL4.IGLProgramShader.FinishAction')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Id'></a>
***
### GLOperationsBase.Id Property
ID, if applicable to operation 
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Id](GL4.IGLShader#GLOFC.GL4.IGLShader.Id 'GLOFC.GL4.IGLShader.Id')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_InstanceCount'></a>
***
### GLOperationsBase.InstanceCount Property
Inherited, Not Applicable to this class 
```csharp
public int InstanceCount { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [InstanceCount](GL4.IGLRenderableItem#GLOFC.GL4.IGLRenderableItem.InstanceCount 'GLOFC.GL4.IGLRenderableItem.InstanceCount')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Name'></a>
***
### GLOperationsBase.Name Property
Name - fixed as Operation 
```csharp
public string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.Name 'GLOFC.GL4.IGLProgramShader.Name')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_RenderData'></a>
***
### GLOperationsBase.RenderData Property
Inherited, Not Applicable to this class 
```csharp
public GLOFC.GL4.IGLRenderItemData RenderData { get; set; }
```
##### Property Value
[IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')

Implements [RenderData](GL4.IGLRenderableItem#GLOFC.GL4.IGLRenderableItem.RenderData 'GLOFC.GL4.IGLRenderableItem.RenderData')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_RenderState'></a>
***
### GLOperationsBase.RenderState Property
Inherited, Not Applicable to this class 
```csharp
public GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')

Implements [RenderState](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.RenderState 'GLOFC.GL4.IGLProgramShader.RenderState'), [RenderState](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_RenderState 'GLOFC.GL4.IGLRenderableItem.RenderState')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_StartAction'></a>
***
### GLOperationsBase.StartAction Property
Called before the operation is about to execute 
```csharp
public System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')

Implements [StartAction](GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.StartAction 'GLOFC.GL4.IGLProgramShader.StartAction')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Visible'></a>
***
### GLOperationsBase.Visible Property
Set to enable or disable this operation when inside a queue (same as Enable)
```csharp
public bool Visible { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Implements [Visible](GL4.IGLRenderableItem#GLOFC.GL4.IGLRenderableItem.Visible 'GLOFC.GL4.IGLRenderableItem.Visible')  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLOperationsBase.Bind(GLRenderState, IGLProgramShader, GLMatrixCalc) Method
Called when operation is attached as a renderable item, execute StartAction and operation
```csharp
public void Bind(GLOFC.GL4.GLRenderState currentstate, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_currentstate'></a>
`currentstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(GLRenderState, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderableItem#GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderableItem.Bind(GLOFC.GL4.GLRenderState, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Dispose()'></a>
***
### GLOperationsBase.Dispose() Method
No action in this class 
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationsBase.Execute(GLMatrixCalc) Method
Defined by specific operation to execute the operation
```csharp
public abstract void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Finish()'></a>
***
### GLOperationsBase.Finish() Method
Called, no action 
```csharp
public void Finish();
```

Implements [Finish()](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Finish() 'GLOFC.GL4.IGLShader.Finish()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLOperationsBase.GetBinary(BinaryFormat) Method
Not applicable to this class 
```csharp
public byte[] GetBinary(out OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetBinary(OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  

Implements [GetBinary(BinaryFormat)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat) 'GLOFC.GL4.IGLProgramShader.GetBinary(OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_()'></a>
***
### GLOperationsBase.GetShader&lt;T&gt;() Method
Not applicable to this class 
```csharp
public T GetShader<T>()
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_()_T'></a>
`T`  
  
##### Returns
[T](GL4.Operations.GLOperationsBase#GLOFC.GL4.Operations.GLOperationsBase.GetShader.T.().T 'GLOFC.GL4.Operations.GLOperationsBase.GetShader&lt;T&gt;().T')  

Implements [GetShader<T>()](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.() 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLOperationsBase.GetShader&lt;T&gt;(ShaderType) Method
Not applicable to this class 
```csharp
public T GetShader<T>(OpenTK.Graphics.OpenGL4.ShaderType t)
    where T : GLOFC.GL4.IGLShader;
```
##### Type parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader_T_(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.Operations.GLOperationsBase#GLOFC.GL4.Operations.GLOperationsBase.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.Operations.GLOperationsBase.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType).T')  

Implements [GetShader<T>(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader.T.(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader&lt;T&gt;(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLOperationsBase.GetShader(ShaderType) Method
Not applicable to this class 
```csharp
public GLOFC.GL4.IGLShader GetShader(OpenTK.Graphics.OpenGL4.ShaderType t);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_GetShader(OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[IGLShader](GL4.IGLShader 'GLOFC.GL4.IGLShader')  

Implements [GetShader(ShaderType)](GLOFC.GL4.IGLProgramShader#GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType) 'GLOFC.GL4.IGLProgramShader.GetShader(OpenTK.Graphics.OpenGL4.ShaderType)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)'></a>
***
### GLOperationsBase.Load(byte[], BinaryFormat) Method
Not applicable to this class 
```csharp
public void Load(byte[] bin, OpenTK.Graphics.OpenGL4.BinaryFormat binformat);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_bin'></a>
`bin` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat)_binformat'></a>
`binformat` [OpenTK.Graphics.OpenGL4.BinaryFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetProgramBinary.xhtml 'OpenTK.Graphics.OpenGL4.BinaryFormat')  
  

Implements [Load(byte[], BinaryFormat)](GLOFC_GL4_IGLProgramShader#GLOFC_GL4_IGLProgramShader_Load(byte___OpenTK_Graphics_OpenGL4_BinaryFormat) 'GLOFC.GL4.IGLProgramShader.Load(byte[], OpenTK.Graphics.OpenGL4.BinaryFormat)')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Render()'></a>
***
### GLOperationsBase.Render() Method
Called when operation is attached as a renderable item, no action
```csharp
public void Render();
```

Implements [Render()](GLOFC.GL4.IGLRenderableItem#GLOFC.GL4.IGLRenderableItem.Render() 'GLOFC.GL4.IGLRenderableItem.Render()')  
  
<a name='GLOFC_GL4_Operations_GLOperationsBase_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationsBase.Start(GLMatrixCalc) Method
Called when operation is attached as a shader
```csharp
public void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationsBase_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
