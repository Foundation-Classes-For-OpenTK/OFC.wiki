#### [GLOFC](index 'index')
### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationStencilOnlyIf Class
```csharp
public class GLOperationStencilOnlyIf : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationStencilOnlyIf  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
## GLOperationStencilOnlyIf.GLOperationStencilOnlyIf(StencilFunction, int, int, StencilFace) Constructor
```csharp
public GLOperationStencilOnlyIf(OpenTK.Graphics.OpenGL4.StencilFunction f, int v=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_f'></a>
`f` [OpenTK.Graphics.OpenGL4.StencilFunction](https://www.google.com/search?q=opengl+StencilFunction 'OpenTK.Graphics.OpenGL4.StencilFunction')  
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_v'></a>
`v` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.google.com/search?q=opengl+StencilFace 'OpenTK.Graphics.OpenGL4.StencilFace')  
  
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationStencilOnlyIf.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
