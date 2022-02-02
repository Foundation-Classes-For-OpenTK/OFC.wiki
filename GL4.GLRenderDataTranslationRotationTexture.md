##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataTranslationRotationTexture Class
Rotation/translation scale with texture bind. Expands on GLRenderDataTranslationRotation  
```csharp
public class GLRenderDataTranslationRotationTexture : GLOFC.GL4.GLRenderDataTranslationRotation
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLRenderDataTranslationRotation](GLOFC_GL4_GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation') &#129106; GLRenderDataTranslationRotationTexture  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)'></a>
***
### GLRenderDataTranslationRotationTexture.GLRenderDataTranslationRotationTexture(IGLTexture, Vector3, float, float, float, float) Constructor
Constructor
```csharp
public GLRenderDataTranslationRotationTexture(GLOFC.GL4.IGLTexture tex, OpenTK.Vector3 p, float rx=0f, float ry=0f, float rz=0f, float scale=1f);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_tex'></a>
`tex` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_rx'></a>
`rx` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_ry'></a>
`ry` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_rz'></a>
`rz` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_float_float_float_float)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### GLRenderDataTranslationRotationTexture.GLRenderDataTranslationRotationTexture(IGLTexture, Vector3, Vector3, float) Constructor
Constructor
```csharp
public GLRenderDataTranslationRotationTexture(GLOFC.GL4.IGLTexture tex, OpenTK.Vector3 p, OpenTK.Vector3 rotp, float scale=1f);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_OpenTK_Vector3_float)_tex'></a>
`tex` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_OpenTK_Vector3_float)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_OpenTK_Vector3_float)_rotp'></a>
`rotp` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_GLRenderDataTranslationRotationTexture(GLOFC_GL4_IGLTexture_OpenTK_Vector3_OpenTK_Vector3_float)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_TextureBind'></a>
***
### GLRenderDataTranslationRotationTexture.TextureBind Property
Texture bind number
```csharp
public int TextureBind { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataTranslationRotationTexture.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind data to uniforms 
```csharp
public override void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotationTexture_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
