##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLMatrixCalcUniformBlock Class
Matrix uniform block stored into uniform buffer 0 (fixed). The uniform block is formatted as follows:  
```csharp
public class GLMatrixCalcUniformBlock : GLOFC.GL4.GLUniformBlock
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') &#129106; [GLUniformBlock](GLOFC_GL4_GLUniformBlock 'GLOFC.GL4.GLUniformBlock') &#129106; GLMatrixCalcUniformBlock  
***
# Constructors
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_GLMatrixCalcUniformBlock()'></a>
***
### GLMatrixCalcUniformBlock.GLMatrixCalcUniformBlock() Constructor
Construct and make the block of this layout:  
layout(std140, binding=0) uniform MatrixCalc  
{  
mat4 ProjectionModelMatrix;  
mat4 ProjectionMatrix;  
mat4 ModelMatrix;  
vec4 TargetPosition;		// vertex position, before ModelMatrix  
vec4 EyePosition;			// vertex position, before ModelMatrix  
float EyeDistance;          // between eye and target  
mat4 ScreenMatrix;			// for co-ordinate transforms between screen coords and display coords  
} mc;  
  
Include in your project by #include UniformStorageBlocks.matrixcalc.glsl  
```csharp
public GLMatrixCalcUniformBlock();
```
  
***
# Fields
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_BindingPoint'></a>
***
### GLMatrixCalcUniformBlock.BindingPoint Field
Binding point 
```csharp
public const int BindingPoint = 0;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Properties
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_MatrixCalcUse'></a>
***
### GLMatrixCalcUniformBlock.MatrixCalcUse Property
Size of matrix block 
```csharp
public int MatrixCalcUse { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_Set(GLOFC_GLMatrixCalc)'></a>
***
### GLMatrixCalcUniformBlock.Set(GLMatrixCalc) Method
Normal set - All up to EyeDistance inclusive  
```csharp
public void Set(GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_Set(GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
The current matrix calc to store information from 
  
  
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_SetFull(GLOFC_GLMatrixCalc)'></a>
***
### GLMatrixCalcUniformBlock.SetFull(GLMatrixCalc) Method
All set - All fields  
```csharp
public void SetFull(GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_SetFull(GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
The current matrix calc to store information from
  
  
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_SetMinimal(GLOFC_GLMatrixCalc)'></a>
***
### GLMatrixCalcUniformBlock.SetMinimal(GLMatrixCalc) Method
Minimal set - ProjectionModelMatrix only  
```csharp
public void SetMinimal(GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_GLMatrixCalcUniformBlock_SetMinimal(GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
The current matrix calc to store information from 
  
  
