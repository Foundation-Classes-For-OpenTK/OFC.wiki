##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB Class
Pipeline shader, Texture, Modelpos, transform  
Requires:  
     location 0 : position: vec4 vertex array of positions. W contains encoded red, next green, blue in 24 bit quantity  
     uniform buffer 0 : GL MatrixCalc  
Out:  
     gl_Position  
     location 0 : vs_textureCoordinate per triangle strip rules - use a fragment shader which understands the order (GLPLFragmentShaderTextureTriStrip)  
     location 1 : worldpos  
     location 2 : flat out vertexid to tell the frag shader what vertex its on instead of using primitive_ID which does not work with primitive restart (does no reset).  
     location 3 : flat out color carried in vertex as a packed RGB value from input location 0 w co-ord  
```csharp
public class GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB_GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB()'></a>
***
### GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB.GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB() Constructor
Constructor 
```csharp
public GLPLVertexShaderTextureWorldCoordWithTriangleStripCoordWRGB();
```
  
