##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation Class
Shader, Common Model Translation, Seperate World pos, transform  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords, w is ignored  
     location 1 : texco-ords   
     location 2 : world-position: vec4 vertex array of world pos for model, instanced, w ignored  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)  
Out:  
     gl_Position  
     location 0 : texco  
     location 1 : modelpos  
     location 2 : instance id  
```csharp
public class GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation()'></a>
***
### GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation.GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation() Constructor
Constructor 
```csharp
public GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation();
```
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation_ModelTranslation'></a>
***
### GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation.ModelTranslation Property
Rotation to apply 
```csharp
public OpenTK.Matrix4 ModelTranslation { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordWithWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
