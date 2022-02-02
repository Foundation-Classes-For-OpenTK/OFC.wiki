##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderDataTranslationRotation Class
Called per object, by the RenderableItem, to bind any data needed to place/rotate the object etc  
Translation,scaling and rotation of object, placed at 0,0,0, to position.  
optional Lookat to look at viewer  
optional texture bind  
```csharp
public class GLRenderDataTranslationRotation :
GLOFC.GL4.IGLRenderItemData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderDataTranslationRotation  

Derived  
&#8627; [GLRenderDataTranslationRotationColor](GL4.GLRenderDataTranslationRotationColor 'GLOFC.GL4.GLRenderDataTranslationRotationColor')  
&#8627; [GLRenderDataTranslationRotationTexture](GL4.GLRenderDataTranslationRotationTexture 'GLOFC.GL4.GLRenderDataTranslationRotationTexture')  

Implements [IGLRenderItemData](GL4.IGLRenderItemData 'GLOFC.GL4.IGLRenderItemData')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)'></a>
***
### GLRenderDataTranslationRotation.GLRenderDataTranslationRotation(float, float, float, float, bool) Constructor
Constructor for rotation and scale. Calclookat determins if look at angle computed
```csharp
public GLRenderDataTranslationRotation(float rxradians=0f, float ryradians=0f, float rzradians=0f, float scale=1f, bool calclookat=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)_rxradians'></a>
`rxradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)_ryradians'></a>
`ryradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)_rzradians'></a>
`rzradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(float_float_float_float_bool)_calclookat'></a>
`calclookat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)'></a>
***
### GLRenderDataTranslationRotation.GLRenderDataTranslationRotation(Vector3, float, float, float, float, bool) Constructor
Constructor for position, rotation and scale. Calclookat determins if look at angle computed
```csharp
public GLRenderDataTranslationRotation(OpenTK.Vector3 p, float rxradians=0f, float ryradians=0f, float rzradians=0f, float scale=1f, bool calclookat=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_rxradians'></a>
`rxradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_ryradians'></a>
`ryradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_rzradians'></a>
`rzradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_float_float_float_float_bool)_calclookat'></a>
`calclookat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_OpenTK_Vector3_float_bool)'></a>
***
### GLRenderDataTranslationRotation.GLRenderDataTranslationRotation(Vector3, Vector3, float, bool) Constructor
Constructor for position, rotation and scale. Calclookat determins if look at angle computed
```csharp
public GLRenderDataTranslationRotation(OpenTK.Vector3 p, OpenTK.Vector3 rotpradians, float sc=1f, bool calclookat=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_OpenTK_Vector3_float_bool)_p'></a>
`p` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_OpenTK_Vector3_float_bool)_rotpradians'></a>
`rotpradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_OpenTK_Vector3_float_bool)_sc'></a>
`sc` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_GLRenderDataTranslationRotation(OpenTK_Vector3_OpenTK_Vector3_float_bool)_calclookat'></a>
`calclookat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_LookAtUniform'></a>
***
### GLRenderDataTranslationRotation.LookAtUniform Property
Look at uniform number 
```csharp
public int LookAtUniform { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Position'></a>
***
### GLRenderDataTranslationRotation.Position Property
Position to translate to
```csharp
public OpenTK.Vector3 Position { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_RotationDegrees'></a>
***
### GLRenderDataTranslationRotation.RotationDegrees Property
Rotation (degrees) 
```csharp
public OpenTK.Vector3 RotationDegrees { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_RotationRadians'></a>
***
### GLRenderDataTranslationRotation.RotationRadians Property
Rotation (radians) 
```csharp
public OpenTK.Vector3 RotationRadians { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Scale'></a>
***
### GLRenderDataTranslationRotation.Scale Property
Scale
```csharp
public float Scale { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Tag'></a>
***
### GLRenderDataTranslationRotation.Tag Property
User data tag 
```csharp
public object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Transform'></a>
***
### GLRenderDataTranslationRotation.Transform Property
Transformation matrix 
```csharp
public OpenTK.Matrix4 Transform { get; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_TransformUniform'></a>
***
### GLRenderDataTranslationRotation.TransformUniform Property
Transform Uniform 
```csharp
public int TransformUniform { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_XRotDegrees'></a>
***
### GLRenderDataTranslationRotation.XRotDegrees Property
X rotation degrees
```csharp
public float XRotDegrees { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_XRotRadians'></a>
***
### GLRenderDataTranslationRotation.XRotRadians Property
X rotation radians 
```csharp
public float XRotRadians { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_YRotDegrees'></a>
***
### GLRenderDataTranslationRotation.YRotDegrees Property
Y rotation degrees
```csharp
public float YRotDegrees { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_YRotRadians'></a>
***
### GLRenderDataTranslationRotation.YRotRadians Property
Y rotation radians 
```csharp
public float YRotRadians { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_ZRotDegrees'></a>
***
### GLRenderDataTranslationRotation.ZRotDegrees Property
Z rotation degrees
```csharp
public float ZRotDegrees { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_ZRotRadians'></a>
***
### GLRenderDataTranslationRotation.ZRotRadians Property
Z rotation radians 
```csharp
public float ZRotRadians { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)'></a>
***
### GLRenderDataTranslationRotation.Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc) Method
Bind data to uniforms 
```csharp
public virtual void Bind(GLOFC.GL4.IGLRenderableItem ri, GLOFC.GL4.IGLProgramShader shader, GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_ri'></a>
`ri` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Bind(IGLRenderableItem, IGLProgramShader, GLMatrixCalc)](GLOFC_GL4_IGLRenderItemData#GLOFC_GL4_IGLRenderItemData_Bind(GLOFC_GL4_IGLRenderableItem_GLOFC_GL4_IGLProgramShader_GLOFC_GLMatrixCalc) 'GLOFC.GL4.IGLRenderItemData.Bind(GLOFC.GL4.IGLRenderableItem, GLOFC.GL4.IGLProgramShader, GLOFC.GLMatrixCalc)')  
  
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Translate(OpenTK_Vector3)'></a>
***
### GLRenderDataTranslationRotation.Translate(Vector3) Method
Translate the position 
```csharp
public void Translate(OpenTK.Vector3 off);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderDataTranslationRotation_Translate(OpenTK_Vector3)_off'></a>
`off` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
  
