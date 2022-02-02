##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Operations](GLOFC-Class-List#GLOFC_GL4_Operations 'GLOFC.GL4.Operations')
***
### GLOperationScissors Class
Operations on Scissors.  
```csharp
public class GLOperationScissors : GLOFC.GL4.Operations.GLOperationsBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLOperationsBase](GLOFC_GL4_Operations_GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase') &#129106; GLOperationScissors  
***
# Constructors
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_GLOFC_GLMatrixCalc)'></a>
***
### GLOperationScissors.GLOperationScissors(int, GLMatrixCalc) Constructor
Setup scissors to screen defined by MatrixCalc  
```csharp
public GLOperationScissors(int viewport, GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
MatrixCalc with current screen setup
  
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle)'></a>
***
### GLOperationScissors.GLOperationScissors(int, Rectangle) Constructor
Setup scissors using open GL co-ords  
```csharp
public GLOperationScissors(int viewport, System.Drawing.Rectangle rectangle);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle)_rectangle'></a>
`rectangle` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
Rectangle in GL co-ords, 0,0 is lower left
  
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)'></a>
***
### GLOperationScissors.GLOperationScissors(int, Rectangle, GLMatrixCalc) Constructor
Setup scissors using MatrixCalc screen co-ords.  
```csharp
public GLOperationScissors(int viewport, System.Drawing.Rectangle rectangle, GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_rectangle'></a>
`rectangle` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
Rectangle in screen co-ords, 0,0 is top left
  
<a name='GLOFC_GL4_Operations_GLOperationScissors_GLOperationScissors(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
MatrixCalc with current screen setup
  
  
***
# Methods
<a name='GLOFC_GL4_Operations_GLOperationScissors_Execute(GLOFC_GLMatrixCalc)'></a>
***
### GLOperationScissors.Execute(GLMatrixCalc) Method
Called by render list and executes the operation 
```csharp
public override void Execute(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Operations_GLOperationScissors_Execute(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
