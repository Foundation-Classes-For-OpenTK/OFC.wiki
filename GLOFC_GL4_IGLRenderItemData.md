#### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
## IGLRenderItemData Interface
Renderable item data, called at binding point
```csharp
public interface IGLRenderItemData
```

Derived  
&#8627; [GLRenderDataColor](GLOFC_GL4_GLRenderDataColor 'GLOFC.GL4.GLRenderDataColor')  
&#8627; [GLRenderDataTexture](GLOFC_GL4_GLRenderDataTexture 'GLOFC.GL4.GLRenderDataTexture')  
&#8627; [GLRenderDataTranslationRotation](GLOFC_GL4_GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation')  
&#8627; [GLRenderDataWorldPositionColor](GLOFC_GL4_GLRenderDataWorldPositionColor 'GLOFC.GL4.GLRenderDataWorldPositionColor')  
### Methods
<a name='GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
## IGLRenderItemData.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind interface, bind data to draw
```csharp
void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GLOFC_GL4_IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GLOFC_GL4_IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
