##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderWorldTextureTriStripNorm Class
Pipeline shader, Texture, Worldpos with normals, Tri Strips, with color feed, Autoscaling  
```csharp
public class GLPLVertexShaderWorldTextureTriStripNorm : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderWorldTextureTriStripNorm  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_GLPLVertexShaderWorldTextureTriStripNorm(float_float_float_bool)'></a>
***
### GLPLVertexShaderWorldTextureTriStripNorm.GLPLVertexShaderWorldTextureTriStripNorm(float, float, float, bool) Constructor
Constructor  
            Requires:  
                 location 0 : position: vec4 vertex array of positions. W contains encoded red, next green, blue in 24 bit quantity  
                 location 1 : normals: vec4 vertex array of normals to add to location 0  
                 uniform 27 : scale - scale of normals   
                 uniform buffer 0 : GL MatrixCalc  
            Out:  
                 gl_Position  
                 location 0 : vs_textureCoordinate per triangle strip rules - use a fragment shader which understands the order (GLPLFragmentShaderTextureTriStrip)  
                 location 1 : worldpos  
                 location 2 : flat out vertexid to tell the frag shader what vertex its on instead of using primitive_ID which does not work with primitive restart (does no reset).  
                 location 3 : flat out color carried in vertex as a packed RGB value from input location 0 w co-ord  
           
```csharp
public GLPLVertexShaderWorldTextureTriStripNorm(float autoscale=0f, float autoscalemin=0.1f, float autoscalemax=3f, bool useeyedistance=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_GLPLVertexShaderWorldTextureTriStripNorm(float_float_float_bool)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_GLPLVertexShaderWorldTextureTriStripNorm(float_float_float_bool)_autoscalemin'></a>
`autoscalemin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Minimum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_GLPLVertexShaderWorldTextureTriStripNorm(float_float_float_bool)_autoscalemax'></a>
`autoscalemax` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_GLPLVertexShaderWorldTextureTriStripNorm(float_float_float_bool)_useeyedistance'></a>
`useeyedistance` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use eye distance to lookat to autoscale, else use distance between object and eye
  
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_SetWidth(float)'></a>
***
### GLPLVertexShaderWorldTextureTriStripNorm.SetWidth(float) Method
Set the width of the tape, before any scaling. 
```csharp
public void SetWidth(float width);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderWorldTextureTriStripNorm_SetWidth(float)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
