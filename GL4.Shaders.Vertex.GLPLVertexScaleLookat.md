##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Vertex](GLOFC-Class-List#GLOFC_GL4_Shaders_Vertex 'GLOFC.GL4.Shaders.Vertex')
***
### GLPLVertexScaleLookat Class
Vertex look at with autoscale, optional uniform common transform, optional generate world pos  
output is either model scaled + worldpos, for use by a tes shader  
or projectionmodelmatrix * (model+worldpos) for use directly by a frag shader  
```csharp
public class GLPLVertexScaleLookat : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLVertexScaleLookat  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)'></a>
***
### GLPLVertexScaleLookat.GLPLVertexScaleLookat(bool, bool, int, bool, bool, float, float, float, bool) Constructor
Constructor  
 Input  
      location 0 : model position: vec4 vertex array of positions model coords, w is ignored. Scaled/autorotated. Optionally used to compute gl_Position  
      location 1 : worldpositions - passed thru to world pos, optionally used to compute gl_Position.  
      location 2 : texcoords optionally passed thru to 0  
      uniform buffer 0 : GL MatrixCalc  
      uniform configurable: objecttransform: mat4 transform of model before world applied (for rotation/scaling)  
 Out:  
      gl_Position: either model position passed thru scaled/rotated, or if generateworldpos = true then projmodelmatrix * (modelpos+worldpos)  
      location 0 : optional tex coords generated  
      location 1 : worldpos copied  
      location 2 : instance id  
```csharp
public GLPLVertexScaleLookat(bool rotatetoviewer=false, bool rotateelevation=true, int commontransformuniform=0, bool texcoords=false, bool generateworldpos=false, float autoscale=0f, float autoscalemin=0.1f, float autoscalemax=3f, bool useeyedistance=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_rotatetoviewer'></a>
`rotatetoviewer` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate in azimuth to viewer
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate in elevation to viewer
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_commontransformuniform'></a>
`commontransformuniform` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 off, else use this uniform binding point as a common transform
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_texcoords'></a>
`texcoords` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Generate tex coords for frag shader
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_generateworldpos'></a>
`generateworldpos` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, pass out ProjModelMatrix * (modelpos+worldpos), else pass out model position scaled and rotated
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_autoscale'></a>
`autoscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
To autoscale distance. Sets the 1.0 scale point.
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_autoscalemin'></a>
`autoscalemin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Minimum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_autoscalemax'></a>
`autoscalemax` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum to scale to
  
<a name='GLOFC_GL4_Shaders_Vertex_GLPLVertexScaleLookat_GLPLVertexScaleLookat(bool_bool_int_bool_bool_float_float_float_bool)_useeyedistance'></a>
`useeyedistance` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use eye distance to lookat to autoscale, else use distance between object and eye
  
  
