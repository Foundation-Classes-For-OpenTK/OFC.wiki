##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationStencilOnlyIf Class
Use after drawing, to set up next draw with stencil conditions, full control  
```csharp
public class GLOperationStencilOnlyIf : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationStencilOnlyIf  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLOperationStencilOnlyIf.GLOperationStencilOnlyIf(StencilFunction, int, int, StencilFace) Constructor
Set up the stencil condition, full control.  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilOpSeparate.xhtml</href>
```csharp
public GLOperationStencilOnlyIf(OpenTK.Graphics.OpenGL4.StencilFunction function, int refvalue=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_function'></a>
`function` [OpenTK.Graphics.OpenGL4.StencilFunction](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFunction')  
Stencil function to use
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_GLOperationStencilOnlyIf(OpenTK_Graphics_OpenGL4_StencilFunction_int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationStencilOnlyIf.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIf_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
