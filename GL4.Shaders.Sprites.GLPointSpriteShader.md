##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Shaders.Sprites](GLOFC-Class-List#GLOFC_GL4_Shaders_Sprites 'GLOFC.GL4.Shaders.Sprites')
***
### GLPointSpriteShader Class
Point sprite shader based on eye position vs sprite position.  Needs point sprite on and program point size   
```csharp
public class GLPointSpriteShader : GLOFC.GL4.Shaders.GLShaderStandard
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLShaderStandard](GLOFC_GL4_Shaders_GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard') &#129106; GLPointSpriteShader  
***
# Constructors
<a name='GLOFC_GL4_Shaders_Sprites_GLPointSpriteShader_GLPointSpriteShader(GLOFC_GL4_IGLTexture_float_float)'></a>
***
### GLPointSpriteShader.GLPointSpriteShader(IGLTexture, float, float) Constructor
Constructor  
```csharp
public GLPointSpriteShader(GLOFC.GL4.IGLTexture tex, float maxsize=120f, float scale=80f);
```
##### Parameters
<a name='GLOFC_GL4_Shaders_Sprites_GLPointSpriteShader_GLPointSpriteShader(GLOFC_GL4_IGLTexture_float_float)_tex'></a>
`tex` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
Texture to use for sprite
  
<a name='GLOFC_GL4_Shaders_Sprites_GLPointSpriteShader_GLPointSpriteShader(GLOFC_GL4_IGLTexture_float_float)_maxsize'></a>
`maxsize` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Maximum size of sprite
  
<a name='GLOFC_GL4_Shaders_Sprites_GLPointSpriteShader_GLPointSpriteShader(GLOFC_GL4_IGLTexture_float_float)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Scalar for sprite vs disatance
  
  
