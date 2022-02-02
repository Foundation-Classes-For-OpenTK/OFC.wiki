##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation Class
Shader, Common Model Translation, Seperate World pos as a matrix, transform of model, common worldpos offset from matrix  
base colour taken from transform for colour shader  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords.   
     vertex 4-7 : transform: mat4 array of transforms, one per instance. Row[3,0-3] = xyz  
             [col=3,row=1] -1 means cull primitive, else used to lookup in colour array and passed to fragment shader as basecolour  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)  
     uniform 23 : common transform to move/scale objects  
Out:  
     gl_Position  
     location 1 modelpos  
     location 2 instance id  
     location 3 basecolour  
```csharp
public class GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation(System_Drawing_Color__)'></a>
***
### GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation.GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation(Color[]) Constructor
Constructor  
```csharp
public GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation(System.Drawing.Color[] basecolours=null);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation(System_Drawing_Color__)_basecolours'></a>
`basecolours` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional, set of basecolours for fragment shader, Matrix[3,3] picks colour
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_ModelTranslation'></a>
***
### GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation.ModelTranslation Property
Translation matrix to rotate all models
```csharp
public OpenTK.Matrix4 ModelTranslation { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_WorldPositionOffset'></a>
***
### GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation.WorldPositionOffset Property
World offset to shift all objects 
```csharp
public OpenTK.Vector3 WorldPositionOffset { get; set; }
```
##### Property Value
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithMatrixWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
