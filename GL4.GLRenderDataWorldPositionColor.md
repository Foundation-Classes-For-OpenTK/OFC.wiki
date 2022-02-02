##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataWorldPositionColor Class
World Position and Color Index bind into one Vector4  
```csharp
public class GLRenderDataWorldPositionColor :
GLOFC.GL4.IGLRenderItemData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderDataWorldPositionColor  

Implements [IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_GLRenderDataWorldPositionColor()'></a>
***
### GLRenderDataWorldPositionColor.GLRenderDataWorldPositionColor() Constructor
Constructor
```csharp
public GLRenderDataWorldPositionColor();
```
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_ColorIndex'></a>
***
### GLRenderDataWorldPositionColor.ColorIndex Property
Color index number (w in Vector4) 
```csharp
public int ColorIndex { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_PositionBind'></a>
***
### GLRenderDataWorldPositionColor.PositionBind Property
Position bind number (xyz in Vector4) 
```csharp
public int PositionBind { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_WorldPosition'></a>
***
### GLRenderDataWorldPositionColor.WorldPosition Property
World position
```csharp
public OpenTK.Vector3 WorldPosition { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataWorldPositionColor.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind to Vector4 Position and ColorIndex to uniforms 
```csharp
public virtual void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataWorldPositionColor_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
