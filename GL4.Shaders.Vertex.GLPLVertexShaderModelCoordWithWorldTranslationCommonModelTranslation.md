##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation Class
Pipeline shader, Common Model Translation, Seperate World pos, transform, autoscaling of model due to eyedistance  
colour is given by an array of basecolours, and the world position.W selectes the base colour  
Requires:  
     location 0 : position: vec4 vertex array of positions model coords  
     location 1 : world-position: vec4 vertex array of world pos for model, instanced.  
                  W>=0 selects the base colour to present, W less or equal to -1 disables the model at this position  
     uniform buffer 0 : GL MatrixCalc  
     uniform 22 : objecttransform: mat4 transform of model before world applied (for rotation/scaling)  
Out:  
     gl_Position  
     location 1 modelpos  
     location 2 instance id  
     location 3 basecolor for fragment shader  
     location 4 drawid (4.6) for multidraws  
```csharp
public class GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)'></a>
***
### GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation.GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(Color[], float, float, float, bool) Constructor
Constructor  
```csharp
public GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System.Drawing.Color[] basecolours=null, float autoscale=0f, float autoscalemin=0.1f, float autoscalemax=3f, bool useeyedistance=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)_basecolours'></a>
`basecolours` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional, set of basecolours for fragment shader, world.W picks index
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)_autoscalemin'></a>
`autoscalemin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Minimum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)_autoscalemax'></a>
`autoscalemax` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation(System_Drawing_Color___float_float_float_bool)_useeyedistance'></a>
`useeyedistance` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use eye distance to lookat to autoscale, else use distance between object and eye
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_ModelTranslation'></a>
***
### GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation.ModelTranslation Property
Translation matrix to rotate all models
```csharp
public OpenTK.Matrix4 ModelTranslation { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation.Start(GLMatrixCalc) Method
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelCoordWithWorldTranslationCommonModelTranslation_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
