##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationStencilOnlyIfEqual Class
Use after drawing, to set up next draw with stencil condition equal  
```csharp
public class GLOperationStencilOnlyIfEqual : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationStencilOnlyIfEqual  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_GLOperationStencilOnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)'></a>
***
### GLOperationStencilOnlyIfEqual.GLOperationStencilOnlyIfEqual(int, int, StencilFace) Constructor
Use after drawing, setup for equal function  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilOpSeparate.xhtml</href>
```csharp
public GLOperationStencilOnlyIfEqual(int refvalue=0, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_GLOperationStencilOnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_GLOperationStencilOnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_GLOperationStencilOnlyIfEqual(int_int_OpenTK_Graphics_OpenGL4_StencilFace)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationStencilOnlyIfEqual.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationStencilOnlyIfEqual_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
