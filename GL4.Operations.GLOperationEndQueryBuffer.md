##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationEndQueryBuffer Class
Operation which unbinds the query buffer. Use if your writing the results of a query to a query buffer.  
must be called to clear the query binding after all conditional work has been done.  
```csharp
public class GLOperationEndQueryBuffer : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationEndQueryBuffer  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationEndQueryBuffer_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationEndQueryBuffer.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationEndQueryBuffer_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
