##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Textures](GLOFC-Class-List#GLOFC_GL4_Textures 'GLOFC.GL4.Textures')
***
### GLBindlessTextureHandleBlock Class
A bindless texture buffer  
This is a Data Block (a Buffer) with ArbID handles in it.  
```csharp
public class GLBindlessTextureHandleBlock : GLOFC.GL4.GLDataBlock
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') &#129106; GLBindlessTextureHandleBlock  
***
# Constructors
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_GLBindlessTextureHandleBlock(int)'></a>
***
### GLBindlessTextureHandleBlock.GLBindlessTextureHandleBlock(int) Constructor
Create a bindless texture handle block on this binding index 
```csharp
public GLBindlessTextureHandleBlock(int bindingindex);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_GLBindlessTextureHandleBlock(int)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_GLBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture__)'></a>
***
### GLBindlessTextureHandleBlock.GLBindlessTextureHandleBlock(int, IGLTexture[]) Constructor
Create a bindless texture handle block on this binding index with this list of textures. Block is filled with ARBIDs 
```csharp
public GLBindlessTextureHandleBlock(int bindingindex, GLOFC.GL4.IGLTexture[] textures);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_GLBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture__)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_GLBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture__)_textures'></a>
`textures` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
***
# Methods
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_WriteHandles(GLOFC_GL4_IGLTexture__)'></a>
***
### GLBindlessTextureHandleBlock.WriteHandles(IGLTexture[]) Method
Write ARBIDs to the bindless texture handle block 
```csharp
public void WriteHandles(GLOFC.GL4.IGLTexture[] textures);
```
##### Parameters
<a name='GLOFC_GL4_Textures_GLBindlessTextureHandleBlock_WriteHandles(GLOFC_GL4_IGLTexture__)_textures'></a>
`textures` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
