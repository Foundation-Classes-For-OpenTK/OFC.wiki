##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationNull Class
Null operation, useful just to allow StartAction to be called at this point  
```csharp
public class GLOperationNull : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationNull  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationNull_GLOperationNull()'></a>
***
### GLOperationNull.GLOperationNull() Constructor
Constructor 
```csharp
public GLOperationNull();
```
  
<a name='GLOFC_GL4_Operations_GLOperationNull_GLOperationNull(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)'></a>
***
### GLOperationNull.GLOperationNull(Action&lt;IGLProgramShader,GLMatrixCalc&gt;) Constructor
Constructor taking the start action 
```csharp
public GLOperationNull(System.Action<GLOFC.GL4.IGLProgramShader,GLOFC.GLMatrixCalc> sa);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationNull_GLOperationNull(System_Action_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc_)_sa'></a>
`sa` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationNull_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationNull.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationNull_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
