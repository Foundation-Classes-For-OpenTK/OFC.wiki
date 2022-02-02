##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderModelWorldTexture Class
Shader, Common Model Translation, Seperate World pos, transform  
```csharp
public class GLPLVertexShaderModelWorldTexture : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderModelWorldTexture  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture_GLPLVertexShaderModelWorldTexture()'></a>
***
### GLPLVertexShaderModelWorldTexture.GLPLVertexShaderModelWorldTexture() Constructor
Constructor   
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
public GLPLVertexShaderModelWorldTexture();
```
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture_ModelTranslation'></a>
***
### GLPLVertexShaderModelWorldTexture.ModelTranslation Property
Rotation to apply 
```csharp
public OpenTK.Matrix4 ModelTranslation { get; set; }
```
##### Property Value
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLVertexShaderModelWorldTexture.Start(GLMatrixCalc) Method
Start shader 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderModelWorldTexture_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
