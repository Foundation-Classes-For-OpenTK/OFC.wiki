##### [GLOFC](index 'index')
#### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationBeginTransformFeedback Class
```csharp
public class GLOperationBeginTransformFeedback : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationBeginTransformFeedback  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)'></a>
***
### GLOperationBeginTransformFeedback.GLOperationBeginTransformFeedback(TransformFeedbackPrimitiveType, GLTransformFeedbackObject, GLBuffer, int, int, int) Constructor
```csharp
public GLOperationBeginTransformFeedback(OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType mode, GLOFC.GL4.GLTransformFeedbackObject obj, GLOFC.GL4.GLBuffer buffer, int bindingindex=0, int offset=0, int size=-1);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_mode'></a>
`mode` [OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.google.com/search?q=opengl+TransformFeedbackPrimitiveType 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')  
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_obj'></a>
`obj` [GLTransformFeedbackObject](GL4.GLTransformFeedbackObject 'GLOFC.GL4.GLTransformFeedbackObject')  
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_buffer'></a>
`buffer` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_offset'></a>
`offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_GLOperationBeginTransformFeedback(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType_GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int_int_int)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_BindingIndex'></a>
***
### GLOperationBeginTransformFeedback.BindingIndex Property
```csharp
public int BindingIndex { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_Mode'></a>
***
### GLOperationBeginTransformFeedback.Mode Property
```csharp
public OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType Mode { get; set; }
```
##### Property Value
[OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.google.com/search?q=opengl+TransformFeedbackPrimitiveType 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_Offset'></a>
***
### GLOperationBeginTransformFeedback.Offset Property
```csharp
public int Offset { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_Size'></a>
***
### GLOperationBeginTransformFeedback.Size Property
```csharp
public int Size { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_TFObj'></a>
***
### GLOperationBeginTransformFeedback.TFObj Property
```csharp
public GLOFC.GL4.GLTransformFeedbackObject TFObj { get; set; }
```
##### Property Value
[GLTransformFeedbackObject](GL4.GLTransformFeedbackObject 'GLOFC.GL4.GLTransformFeedbackObject')
  
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_VaryingBuffer'></a>
***
### GLOperationBeginTransformFeedback.VaryingBuffer Property
```csharp
public GLOFC.GL4.GLBuffer VaryingBuffer { get; set; }
```
##### Property Value
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationBeginTransformFeedback.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationBeginTransformFeedback_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
