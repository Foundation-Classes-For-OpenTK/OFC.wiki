##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLVolumetricUniformBlock Class
Uniform block to store volumetric control information into  
```csharp
public class GLVolumetricUniformBlock : GLOFC.GL4.GLUniformBlock
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') &#129106; [GLUniformBlock](GLOFC_GL4_GLUniformBlock 'GLOFC.GL4.GLUniformBlock') &#129106; GLVolumetricUniformBlock  
***
# Constructors
<a name='GLOFC_GL4_GLVolumetricUniformBlock_GLVolumetricUniformBlock(int)'></a>
***
### GLVolumetricUniformBlock.GLVolumetricUniformBlock(int) Constructor
Construct and set the binding point 
```csharp
public GLVolumetricUniformBlock(int bindingpoint=1);
```
##### Parameters
<a name='GLOFC_GL4_GLVolumetricUniformBlock_GLVolumetricUniformBlock(int)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Methods
<a name='GLOFC_GL4_GLVolumetricUniformBlock_Set(GLOFC_GLMatrixCalc_OpenTK_Vector4___float)'></a>
***
### GLVolumetricUniformBlock.Set(GLMatrixCalc, Vector4[], float) Method
Set up the volumetirc block  
if slicesize=0, we take 1 slice in the middle of the z volume, otherwise we slice up min/max z by slicesize  
```csharp
public int Set(GLOFC.GLMatrixCalc matrixcalc, OpenTK.Vector4[] boundingbox, float slicesize);
```
##### Parameters
<a name='GLOFC_GL4_GLVolumetricUniformBlock_Set(GLOFC_GLMatrixCalc_OpenTK_Vector4___float)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
Matrix calc to provide model matrix
  
<a name='GLOFC_GL4_GLVolumetricUniformBlock_Set(GLOFC_GLMatrixCalc_OpenTK_Vector4___float)_boundingbox'></a>
`boundingbox` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Bounding box of volumetric draw
  
<a name='GLOFC_GL4_GLVolumetricUniformBlock_Set(GLOFC_GLMatrixCalc_OpenTK_Vector4___float)_slicesize'></a>
`slicesize` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Slice slice of each plane
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
