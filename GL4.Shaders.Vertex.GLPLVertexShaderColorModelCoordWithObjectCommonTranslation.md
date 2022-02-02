##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderColorModelCoordWithObjectCommonTranslation Class
Shader, Translation, Color, Common transform, Object transform  
Requires:  
     location 0 : position: vec4 vertex array of model positions  
     location 1 : vec4 colours of vertexs  
     uniform 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 array of transforms  
     uniform 23 : commontransform: mat4 array of transforms  
Out:  
     location 0 : vs_textureCoordinate  
     gl_Position  
```csharp
public class GLPLVertexShaderColorModelCoordWithObjectCommonTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderColorModelCoordWithObjectCommonTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectCommonTranslation_GLPLVertexShaderColorModelCoordWithObjectCommonTranslation()'></a>
***
### GLPLVertexShaderColorModelCoordWithObjectCommonTranslation.GLPLVertexShaderColorModelCoordWithObjectCommonTranslation() Constructor
Constructor 
```csharp
public GLPLVertexShaderColorModelCoordWithObjectCommonTranslation();
```
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectCommonTranslation_Transform'></a>
***
### GLPLVertexShaderColorModelCoordWithObjectCommonTranslation.Transform Property
Common transform for rotation 
```csharp
public GLOFC.GL4.GLRenderDataTranslationRotation Transform { get; set; }
```
##### Property Value
[GLRenderDataTranslationRotation](GL4.GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectCommonTranslation_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderColorModelCoordWithObjectCommonTranslation.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderColorModelCoordWithObjectCommonTranslation_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
