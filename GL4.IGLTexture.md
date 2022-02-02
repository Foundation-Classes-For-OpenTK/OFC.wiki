##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### IGLTexture Interface
Texture interface 
```csharp
public interface IGLTexture :
System.IDisposable
```

Derived  
&#8627; [GLTextureBase](GL4.Textures.GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_IGLTexture_ArbNumber'></a>
***
### IGLTexture.ArbNumber Property
ARB ID of texture. Call to assign.
```csharp
long ArbNumber { get; }
```
##### Property Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
  
<a name='GLOFC_GL4_IGLTexture_Height'></a>
***
### IGLTexture.Height Property
Image Height
```csharp
int Height { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_IGLTexture_Id'></a>
***
### IGLTexture.Id Property
GL ID
```csharp
int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_IGLTexture_Width'></a>
***
### IGLTexture.Width Property
Image width. Primary width of mipmap level 0 bitmap on first array entry
```csharp
int Width { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_IGLTexture_AcquireArbId()'></a>
***
### IGLTexture.AcquireArbId() Method
Ask for an ARB ID for this texture.
```csharp
long AcquireArbId();
```
##### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
<a name='GLOFC_GL4_IGLTexture_Bind(int)'></a>
***
### IGLTexture.Bind(int) Method
Bind image to texture binding point. Textures have a chance to bind themselves, called either by instance data (if per object texture) or by shader (either internally or via StartAction)
```csharp
void Bind(int bindingpoint);
```
##### Parameters
<a name='GLOFC_GL4_IGLTexture_Bind(int)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
