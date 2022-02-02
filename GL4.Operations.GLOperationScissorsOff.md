##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationScissorsOff Class
Turn off scissors  
```csharp
public class GLOperationScissorsOff : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationScissorsOff  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationScissorsOff_GLOperationScissorsOff(int)'></a>
***
### GLOperationScissorsOff.GLOperationScissorsOff(int) Constructor
Constructor. Viewport is the number to turn off 
```csharp
public GLOperationScissorsOff(int viewport);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissorsOff_GLOperationScissorsOff(int)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationScissorsOff_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationScissorsOff.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissorsOff_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
