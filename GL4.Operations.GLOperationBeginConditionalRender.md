##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationBeginConditionalRender Class
Begin condition render on objects in list  
```csharp
public class GLOperationBeginConditionalRender : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationBeginConditionalRender  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationBeginConditionalRender_GLOperationBeginConditionalRender(int_OpenTK_Graphics_OpenGL4_ConditionalRenderType)'></a>
***
### GLOperationBeginConditionalRender.GLOperationBeginConditionalRender(int, ConditionalRenderType) Constructor
Constructor  
```csharp
public GLOperationBeginConditionalRender(int id, OpenTK.Graphics.OpenGL4.ConditionalRenderType mode);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationBeginConditionalRender_GLOperationBeginConditionalRender(int_OpenTK_Graphics_OpenGL4_ConditionalRenderType)_id'></a>
`id` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Specifies the name of an occlusion query object whose results are used to determine if the rendering commands are discarde
  
<a name='GLOFC_GL4_Operations_GLOperationBeginConditionalRender_GLOperationBeginConditionalRender(int_OpenTK_Graphics_OpenGL4_ConditionalRenderType)_mode'></a>
`mode` [OpenTK.Graphics.OpenGL4.ConditionalRenderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginConditionalRender.xhtml 'OpenTK.Graphics.OpenGL4.ConditionalRenderType')  
Specifies how this interprets the results of the occlusion query. 
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationBeginConditionalRender_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationBeginConditionalRender.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationBeginConditionalRender_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
