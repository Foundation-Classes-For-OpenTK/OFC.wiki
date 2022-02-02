##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataColor Class
Bind color data  
```csharp
public class GLRenderDataColor :
GLOFC.GL4.IGLRenderItemData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderDataColor  

Implements [IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataColor_GLRenderDataColor(System_Drawing_Color_int)'></a>
***
### GLRenderDataColor.GLRenderDataColor(Color, int) Constructor
Constructor
```csharp
public GLRenderDataColor(System.Drawing.Color c, int uniformbinding=25);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataColor_GLRenderDataColor(System_Drawing_Color_int)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_GL4_GLRenderDataColor_GLRenderDataColor(System_Drawing_Color_int)_uniformbinding'></a>
`uniformbinding` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataColor_ColorBind'></a>
***
### GLRenderDataColor.ColorBind Property
Color bind number 
```csharp
public int ColorBind { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataColor.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind color data to uniform 
```csharp
public virtual void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
