##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationSetStencil Class
Quick stencil setup   
```csharp
public class GLOperationSetStencil : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationSetStencil  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)'></a>
***
### GLOperationSetStencil.GLOperationSetStencil(int, int, StencilFace, int) Constructor
Setup and enable stencil  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilOpSeparate.xhtml</href>  
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilMask.xhtml</href>
```csharp
public GLOperationSetStencil(int refvalue=1, int mask=255, OpenTK.Graphics.OpenGL4.StencilFace face=OpenTK.Graphics.OpenGL4.StencilFace.FrontAndBack, int stencilactivebits=255);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_refvalue'></a>
`refvalue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference value
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_mask'></a>
`mask` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Stencil test mask (ref AND mask) func (stencil AND mask)
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_face'></a>
`face` [OpenTK.Graphics.OpenGL4.StencilFace](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glStencilFuncSeparate.xhtml 'OpenTK.Graphics.OpenGL4.StencilFace')  
For this face (default front and back) perform stencil operation on
  
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_GLOperationSetStencil(int_int_OpenTK_Graphics_OpenGL4_StencilFace_int)_stencilactivebits'></a>
`stencilactivebits` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Which bits are allowed to change when writing V to stencil buffer
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationSetStencil.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationSetStencil_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
