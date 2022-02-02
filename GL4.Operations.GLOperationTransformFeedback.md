##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationTransformFeedback Class
Operations for transform feedback  
```csharp
public class GLOperationTransformFeedback : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationTransformFeedback  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)'></a>
***
### GLOperationTransformFeedback.GLOperationTransformFeedback(TransformFeedbackPrimitiveType, GLTransformFeedback, GLBuffer[], int[], int[]) Constructor
Constructor, sets up transform parameters.   
See <href>https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginTransformFeedback.xhtml</href>
```csharp
public GLOperationTransformFeedback(OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType primitivetype, GLOFC.GL4.GLTransformFeedback transformfeedback, GLOFC.GL4.GLBuffer[] buffers, int[] offset=null, int[] size=null);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)_primitivetype'></a>
`primitivetype` [OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginTransformFeedback.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')  
Primitive type for transform feedback (Points/Lines/Triangles) 
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)_transformfeedback'></a>
`transformfeedback` [GLTransformFeedback](GL4.GLTransformFeedback 'GLOFC.GL4.GLTransformFeedback')  
The GLTransformfeedback instance, previously created. Created externally as it does not have to be created per render
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)_buffers'></a>
`buffers` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of buffers to receive the transform feedback into, starting at index 0. Must be created and allocated with DynamicCopy. See <href>https://www.khronos.org/opengl/wiki/Transform_Feedback</href> for details on how to use multiple buffers
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Offset into buffer if size != -1
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_GLOperationTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedback_GLOFC_GL4_GLBuffer___int___int__)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Buffer area allocated. If size == -1, all of buffer
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_Offsets'></a>
***
### GLOperationTransformFeedback.Offsets Property
List of offsets into the buffer to map. Must be set if size if not null
```csharp
public int[] Offsets { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_PrimitiveType'></a>
***
### GLOperationTransformFeedback.PrimitiveType Property
Transform feedback Primitive type 
```csharp
public OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType PrimitiveType { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginTransformFeedback.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_Sizes'></a>
***
### GLOperationTransformFeedback.Sizes Property
List of length of buffer area to use. If null, means all of buffer 
```csharp
public int[] Sizes { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_TransformFeedback'></a>
***
### GLOperationTransformFeedback.TransformFeedback Property
Transform feedback instance 
```csharp
public GLOFC.GL4.GLTransformFeedback TransformFeedback { get; set; }
```
##### Property Value
[GLTransformFeedback](GL4.GLTransformFeedback 'GLOFC.GL4.GLTransformFeedback')
  
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_VaryingBuffers'></a>
***
### GLOperationTransformFeedback.VaryingBuffers Property
Varying buffers, one per bindingindex 
```csharp
public GLOFC.GL4.GLBuffer[] VaryingBuffers { get; set; }
```
##### Property Value
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationTransformFeedback.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationTransformFeedback_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
