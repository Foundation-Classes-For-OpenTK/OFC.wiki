##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### IGLRenderableItem Interface
Renderable item interface
```csharp
public interface IGLRenderableItem
```

Derived  
&#8627; [GLRenderableItem](GL4.GLRenderableItem 'GLOFC.GL4.GLRenderableItem')  
&#8627; [GLOperationsBase](GL4.Operations.GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase')  
***
# Properties
<a name='GLOFC_GL4_IGLRenderableItem_DrawCount'></a>
***
### IGLRenderableItem.DrawCount Property
Number of draws 
```csharp
int DrawCount { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_IGLRenderableItem_InstanceCount'></a>
***
### IGLRenderableItem.InstanceCount Property
Number of instances to draw 
```csharp
int InstanceCount { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_IGLRenderableItem_RenderData'></a>
***
### IGLRenderableItem.RenderData Property
Optional render data to bind 
```csharp
GLOFC.GL4.IGLRenderItemData RenderData { get; set; }
```
##### Property Value
[IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')
  
<a name='GLOFC_GL4_IGLRenderableItem_RenderState'></a>
***
### IGLRenderableItem.RenderState Property
Optional (but normally set) RenderState to enforce on draw 
```csharp
GLOFC.GL4.GLRenderState RenderState { get; set; }
```
##### Property Value
[GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')
  
<a name='GLOFC_GL4_IGLRenderableItem_Visible'></a>
***
### IGLRenderableItem.Visible Property
If Visible 
```csharp
bool Visible { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### IGLRenderableItem.Bind(GLRenderState, IGLProgramShader, GLMatrixCalc) Method
Bind interface, bind data to draw
```csharp
void Bind(GLOFC.GL4.GLRenderState rc, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_rc'></a>
`rc` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_IGLRenderableItem_Bind(GLOFC_GL4_GLRenderState_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_IGLRenderableItem_Render()'></a>
***
### IGLRenderableItem.Render() Method
Render interface, execute draw 
```csharp
void Render();
```
  
