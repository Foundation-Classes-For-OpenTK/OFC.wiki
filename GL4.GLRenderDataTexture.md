##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataTexture Class
Texture only bind  
```csharp
public class GLRenderDataTexture :
GLOFC.GL4.IGLRenderItemData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderDataTexture  

Implements [IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture_int)'></a>
***
### GLRenderDataTexture.GLRenderDataTexture(IGLTexture, int) Constructor
Constructor for a single texture
```csharp
public GLRenderDataTexture(GLOFC.GL4.IGLTexture tex, int bind=1);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture_int)_tex'></a>
`tex` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
  
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture_int)_bind'></a>
`bind` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture___int)'></a>
***
### GLRenderDataTexture.GLRenderDataTexture(IGLTexture[], int) Constructor
Constructor, taking an array of textures to bind from bind position onwards
```csharp
public GLRenderDataTexture(GLOFC.GL4.IGLTexture[] tex, int bind=1);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture___int)_tex'></a>
`tex` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLRenderDataTexture_GLRenderDataTexture(GLOFC_GL4_IGLTexture___int)_bind'></a>
`bind` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataTexture_TextureBind'></a>
***
### GLRenderDataTexture.TextureBind Property
Texture bind start number 
```csharp
public int TextureBind { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataTexture.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind textures 
```csharp
public virtual void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
