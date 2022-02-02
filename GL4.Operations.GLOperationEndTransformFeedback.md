##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationEndTransformFeedback Class
Object to end transform feedback set up by GLOperationTransformFeedback  
```csharp
public class GLOperationEndTransformFeedback : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationEndTransformFeedback  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_Operations_GLOperationTransformFeedback)'></a>
***
### GLOperationEndTransformFeedback.GLOperationEndTransformFeedback(GLOperationTransformFeedback) Constructor
Constructor  
```csharp
public GLOperationEndTransformFeedback(GLOFC.GL4.Operations.GLOperationTransformFeedback transformfeedback);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_GLOperationEndTransformFeedback(GLOFC_GL4_Operations_GLOperationTransformFeedback)_transformfeedback'></a>
`transformfeedback` [GLOperationTransformFeedback](GL4.Operations.GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback')  
The GLTransformfeedback instance, previously created
  
  
***
# Properties
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_TransformFeedbackOperation'></a>
***
### GLOperationEndTransformFeedback.TransformFeedbackOperation Property
Transform feedback operation 
```csharp
public GLOFC.GL4.Operations.GLOperationTransformFeedback TransformFeedbackOperation { get; set; }
```
##### Property Value
[GLOperationTransformFeedback](GL4.Operations.GLOperationTransformFeedback 'GLOFC.GL4.Operations.GLOperationTransformFeedback')
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationEndTransformFeedback.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndTransformFeedback_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
