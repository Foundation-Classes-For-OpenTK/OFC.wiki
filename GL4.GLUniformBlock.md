##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLUniformBlock Class
Uniform blocks - std140 only.  Blocks are global across shaders.  IDs really need to be unique or you will have to rebind   
```csharp
public class GLUniformBlock : GLOFC.GL4.GLDataBlock
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') &#129106; GLUniformBlock  

Derived  
&#8627; [GLMatrixCalcUniformBlock](GL4.GLMatrixCalcUniformBlock 'GLOFC.GL4.GLMatrixCalcUniformBlock')  
&#8627; [GLVolumetricUniformBlock](GL4.GLVolumetricUniformBlock 'GLOFC.GL4.GLVolumetricUniformBlock')  
***
# Constructors
<a name='GLOFC_GL4_GLUniformBlock_GLUniformBlock(int)'></a>
***
### GLUniformBlock.GLUniformBlock(int) Constructor
Construct and bind to binding index
```csharp
public GLUniformBlock(int bindingindex);
```
##### Parameters
<a name='GLOFC_GL4_GLUniformBlock_GLUniformBlock(int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
