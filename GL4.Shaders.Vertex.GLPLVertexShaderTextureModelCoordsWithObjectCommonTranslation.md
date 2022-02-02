##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation Class
Shader, Translation, Texture, Common transform, Object transform, Auto Scale  
uniform 22 should be supplied via RenderItemData  
Requires:  
     location 0 : position: vec4 vertex array of model positions  
     location 1 : vec2 texture co-ords  
     uniform 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 array of transforms  
     uniform 23 : commontransform: mat4 array of transforms  
Out:  
     location 0: vs_textureCoordinate  
     gl_Position  
```csharp
public class GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float_float_float_bool)'></a>
***
### GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation.GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float, float, float, bool) Constructor
Constructor  
```csharp
public GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float autoscale=0f, float autoscalemin=0.1f, float autoscalemax=3f, bool useeyedistance=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float_float_float_bool)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float_float_float_bool)_autoscalemin'></a>
`autoscalemin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Minimum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float_float_float_bool)_autoscalemax'></a>
`autoscalemax` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation(float_float_float_bool)_useeyedistance'></a>
`useeyedistance` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use eye distance to lookat to autoscale, else use distance between object and eye
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_Transform'></a>
***
### GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation.Transform Property
Rotation to apply 
```csharp
public GLOFC.GL4.GLRenderDataTranslationRotation Transform { get; set; }
```
##### Property Value
[GLRenderDataTranslationRotation](GL4.GLRenderDataTranslationRotation 'GLOFC.GL4.GLRenderDataTranslationRotation')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureModelCoordsWithObjectCommonTranslation_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
