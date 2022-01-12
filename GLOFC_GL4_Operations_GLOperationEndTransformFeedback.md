#### [GLOFC](index 'index')
### [GLOFC.GL4.Operations](index#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
## GLOperationEndTransformFeedback Class
```csharp
public class GLOperationEndTransformFeedback : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationEndTransformFeedback  
### Constructors
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int)'></a>
## GLOperationEndTransformFeedback.GLOperationEndTransformFeedback(GLTransformFeedbackObject, GLBuffer, int) Constructor
```csharp
public GLOperationEndTransformFeedback(GLOFC.GL4.GLTransformFeedbackObject obj, GLOFC.GL4.GLBuffer buffer, int bindingindex=0);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int)_obj'></a>
`obj` [GLTransformFeedbackObject](GLOFC_GL4_GLTransformFeedbackObject 'GLOFC.GL4.GLTransformFeedbackObject')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int)_buffer'></a>
`buffer` [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_GLTransformFeedbackObject_GLOFC_GL4_GLBuffer_int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
### Properties
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_BindingIndex'></a>
## GLOperationEndTransformFeedback.BindingIndex Property
```csharp
public int BindingIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_TFObj'></a>
## GLOperationEndTransformFeedback.TFObj Property
```csharp
public GLOFC.GL4.GLTransformFeedbackObject TFObj { get; set; }
```
#### Property Value
[GLTransformFeedbackObject](GLOFC_GL4_GLTransformFeedbackObject 'GLOFC.GL4.GLTransformFeedbackObject')
  
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_VaryingBuffer'></a>
## GLOperationEndTransformFeedback.VaryingBuffer Property
```csharp
public GLOFC.GL4.GLBuffer VaryingBuffer { get; set; }
```
#### Property Value
[GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer')
  
### Methods
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_Execute(GLOFC_GLMatrixCalc)'></a>
## GLOperationEndTransformFeedback.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
