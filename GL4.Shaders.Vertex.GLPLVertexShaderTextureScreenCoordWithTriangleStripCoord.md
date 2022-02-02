##### [GLOFC](index 'index')
#### [GLOFC.GL4.Shaders.Vertex](index#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord Class
Shader, Texture, real screen coords (0-glcontrol.Width,0-glcontrol.height, 0,0 at top left)  
Requires:  
     location 0 : position: vec4 vertex array of real screen coords in the x/y/z slots.  w is passed thru on out 3  
     uniform buffer 0 : GL MatrixCalc with ScreenMatrix set up  
Out:  
     gl_Position  
     location 0 : vec2 vs_textureCoordinate per triangle strip rules  
     location 1 : worldpos  
     location 2 : flat out vertexid to tell the frag shader what vertex its on instead of using primitive_ID which does not work with primitive restart (does no reset).  
     location 3 : flat out w for fragshader.  
     
```csharp
public class GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord_GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord()'></a>
***
### GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord.GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord() Constructor
Constructor 
```csharp
public GLPLVertexShaderTextureScreenCoordWithTriangleStripCoord();
```
  
