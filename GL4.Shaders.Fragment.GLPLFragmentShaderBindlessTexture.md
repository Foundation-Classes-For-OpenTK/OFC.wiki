##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Fragment](GLOFC-Class-List#GLOFC_GL4_Shaders_Fragment 'GLOFC.GL4.Shaders.Fragment')
***
### GLPLFragmentShaderBindlessTexture Class
Pipeline shader, texture shader,  
renders an texture ARB dependent either on primitive number/2 (so to be used with a triangle strip) or image id in location 2  
With alphablending and discard if transparent  
```csharp
public class GLPLFragmentShaderBindlessTexture : GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderPipelineComponentShadersBase](GLOFC_GL4_Shaders_GLShaderPipelineComponentShadersBase 'GLOFC.GL4.Shaders.GLShaderPipelineComponentShadersBase') &#129106; GLPLFragmentShaderBindlessTexture  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_GLPLFragmentShaderBindlessTexture(int_bool_bool_bool)'></a>
***
### GLPLFragmentShaderBindlessTexture.GLPLFragmentShaderBindlessTexture(int, bool, bool, bool) Constructor
Constructor  
Requires:  
     location 0 : vs_texturecoordinate : vec2 of texture co-ord   
     location 3 : flat in wvalue for opacity control (if enabled by usealphablending)  
     location 4 : image id (if useprimidover2=false)  
     uniform binding config: ARB bindless texture handles, int 64s  
     location 24 : uniform of texture offset (written by start automatically)  
```csharp
public GLPLFragmentShaderBindlessTexture(int arbblock, bool usealphablending=false, bool discardiftransparent=false, bool useprimidover2=true);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_GLPLFragmentShaderBindlessTexture(int_bool_bool_bool)_arbblock'></a>
`arbblock` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Binding number of ARB Block
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_GLPLFragmentShaderBindlessTexture(int_bool_bool_bool)_usealphablending'></a>
`usealphablending` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Alpha blend on/off
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_GLPLFragmentShaderBindlessTexture(int_bool_bool_bool)_discardiftransparent'></a>
`discardiftransparent` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Discard if pixel is low intensity
  
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_GLPLFragmentShaderBindlessTexture(int_bool_bool_bool)_useprimidover2'></a>
`useprimidover2` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Use primitive/2 as texture object number, else use location 4
  
  
***
# Properties
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_TexOffset'></a>
***
### GLPLFragmentShaderBindlessTexture.TexOffset Property
Offset of texture in object, 0-1 
```csharp
public OpenTK.Vector2 TexOffset { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')
  
***
# Methods
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_Start(GLOFC_GLMatrixCalc)'></a>
***
### GLPLFragmentShaderBindlessTexture.Start(GLMatrixCalc) Method
Shader start 
```csharp
public override void Start(GLOFC.GLMatrixCalc c);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Fragment_GLPLFragmentShaderBindlessTexture_Start(GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  

Implements [Start(GLMatrixCalc)](GLOFC.GL4.IGLShader#GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc) 'GLOFC.GL4.IGLShader.Start(GLOFC.GLMatrixCalc)')  
  
