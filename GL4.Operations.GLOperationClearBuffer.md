##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationClearBuffer Class
Clear one or more buffers  
```csharp
public class GLOperationClearBuffer : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationClearBuffer  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationClearBuffer_GLOperationClearBuffer(OpenTK_Graphics_OpenGL_ClearBufferMask)'></a>
***
### GLOperationClearBuffer.GLOperationClearBuffer(ClearBufferMask) Constructor
Constructor 
```csharp
public GLOperationClearBuffer(OpenTK.Graphics.OpenGL.ClearBufferMask mask);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationClearBuffer_GLOperationClearBuffer(OpenTK_Graphics_OpenGL_ClearBufferMask)_mask'></a>
`mask` [OpenTK.Graphics.OpenGL.ClearBufferMask](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glClear.xml 'OpenTK.Graphics.OpenGL.ClearBufferMask')  
Which buffers to clear
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationClearBuffer_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationClearBuffer.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationClearBuffer_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
