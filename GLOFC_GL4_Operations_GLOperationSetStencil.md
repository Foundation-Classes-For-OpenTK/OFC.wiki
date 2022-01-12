#### [GLOFC](index 'index')
### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationSetStencil Class
```csharp
public class GLOperationSetStencil : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationSetStencil  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)'></a>
## GLOperationSetStencil.GLOperationSetStencil(int, int, StencilFace, int) Constructor
```csharp
public GLOperationSetStencil(int v=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack, int stencilactivebits=255);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_v'></a>
`v` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.google.com/search?q=opengl+StencilFace 'OpenTK.Graphics.OpenGL4.StencilFace')  
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_stencilactivebits'></a>
`stencilactivebits` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationSetStencil.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
