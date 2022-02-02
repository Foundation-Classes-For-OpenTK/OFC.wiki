##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLItemsList Class
This is a memory class in which you can register GL type items and it will manage them   
Items have names to find them again  
```csharp
public class GLItemsList :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLItemsList  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_GLItemsList_StackTrace'></a>
***
### GLItemsList.StackTrace Property
Enable for stack tracing on disposal. A stack trace at every add/creation is kept 
```csharp
public static bool StackTrace { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_GLItemsList_AB(string)'></a>
***
### GLItemsList.AB(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public GLOFC.GL4.GLAtomicBlock AB(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_AB(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_Bitmaps_GLBitmaps_string)'></a>
***
### GLItemsList.Add(GLBitmaps, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.Bitmaps.GLBitmaps Add(GLOFC.GL4.Bitmaps.GLBitmaps disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_Bitmaps_GLBitmaps_string)_disp'></a>
`disp` [GLBitmaps](GL4.Bitmaps.GLBitmaps 'GLOFC.GL4.Bitmaps.GLBitmaps')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_Bitmaps_GLBitmaps_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBitmaps](GL4.Bitmaps.GLBitmaps 'GLOFC.GL4.Bitmaps.GLBitmaps')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLAtomicBlock_string)'></a>
***
### GLItemsList.Add(GLAtomicBlock, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.GLAtomicBlock Add(GLOFC.GL4.GLAtomicBlock disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLAtomicBlock_string)_disp'></a>
`disp` [GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLAtomicBlock_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLBuffer_string)'></a>
***
### GLItemsList.Add(GLBuffer, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.GLBuffer Add(GLOFC.GL4.GLBuffer disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLBuffer_string)_disp'></a>
`disp` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLBuffer_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLStorageBlock_string)'></a>
***
### GLItemsList.Add(GLStorageBlock, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.GLStorageBlock Add(GLOFC.GL4.GLStorageBlock disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLStorageBlock_string)_disp'></a>
`disp` [GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLStorageBlock_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLUniformBlock_string)'></a>
***
### GLItemsList.Add(GLUniformBlock, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.GLUniformBlock Add(GLOFC.GL4.GLUniformBlock disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLUniformBlock_string)_disp'></a>
`disp` [GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLUniformBlock_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLVertexArray_string)'></a>
***
### GLItemsList.Add(GLVertexArray, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.GLVertexArray Add(GLOFC.GL4.GLVertexArray disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLVertexArray_string)_disp'></a>
`disp` [GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_GLVertexArray_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLPipelineComponentShader_string)'></a>
***
### GLItemsList.Add(IGLPipelineComponentShader, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.IGLPipelineComponentShader Add(GLOFC.GL4.IGLPipelineComponentShader disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLPipelineComponentShader_string)_disp'></a>
`disp` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLPipelineComponentShader_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLProgramShader_string)'></a>
***
### GLItemsList.Add(IGLProgramShader, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.IGLProgramShader Add(GLOFC.GL4.IGLProgramShader disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLProgramShader_string)_disp'></a>
`disp` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLProgramShader_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLTexture_string)'></a>
***
### GLItemsList.Add(IGLTexture, string) Method
Add this type with an optional name 
```csharp
public GLOFC.GL4.IGLTexture Add(GLOFC.GL4.IGLTexture disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLTexture_string)_disp'></a>
`disp` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
  
<a name='GLOFC_GL4_GLItemsList_Add(GLOFC_GL4_IGLTexture_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')  
  
<a name='GLOFC_GL4_GLItemsList_Add(System_Drawing_Bitmap_string)'></a>
***
### GLItemsList.Add(Bitmap, string) Method
Add this type with an optional name 
```csharp
public System.Drawing.Bitmap Add(System.Drawing.Bitmap disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(System_Drawing_Bitmap_string)_disp'></a>
`disp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_GL4_GLItemsList_Add(System_Drawing_Bitmap_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_GL4_GLItemsList_Add(System_IDisposable_string)'></a>
***
### GLItemsList.Add(IDisposable, string) Method
Add this type with an optional name 
```csharp
public void Add(System.IDisposable disp, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Add(System_IDisposable_string)_disp'></a>
`disp` [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
  
<a name='GLOFC_GL4_GLItemsList_Add(System_IDisposable_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_GLItemsList_B(string)'></a>
***
### GLItemsList.B(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public GLOFC.GL4.GLBuffer B(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_B(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_Bitmap(string)'></a>
***
### GLItemsList.Bitmap(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public System.Drawing.Bitmap Bitmap(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Bitmap(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_GL4_GLItemsList_Contains(string)'></a>
***
### GLItemsList.Contains(string) Method
Get existing item by name
```csharp
public bool Contains(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Contains(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLItemsList_Dispose()'></a>
***
### GLItemsList.Dispose() Method
Dispose of all objects 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLItemsList_Dispose(object)'></a>
***
### GLItemsList.Dispose(object) Method
Dispose of this object 
```csharp
public void Dispose(object obj);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Dispose(object)_obj'></a>
`obj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
<a name='GLOFC_GL4_GLItemsList_Get_T_(string)'></a>
***
### GLItemsList.Get&lt;T&gt;(string) Method
Get this type by name, will except if not found or wrong type 
```csharp
public T Get<T>(string name);
```
##### Type parameters
<a name='GLOFC_GL4_GLItemsList_Get_T_(string)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Get_T_(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[T](GL4.GLItemsList#GLOFC.GL4.GLItemsList.Get.T.(string).T 'GLOFC.GL4.GLItemsList.Get&lt;T&gt;(string).T')  
  
<a name='GLOFC_GL4_GLItemsList_GetPLComponent_T_(string_OpenTK_Graphics_OpenGL4_ShaderType)'></a>
***
### GLItemsList.GetPLComponent&lt;T&gt;(string, ShaderType) Method
Get a pipeline shader of this type from the GLShaderPipeline of this name, will except if not found or wrong type 
```csharp
public T GetPLComponent<T>(string name, OpenTK.Graphics.OpenGL4.ShaderType t);
```
##### Type parameters
<a name='GLOFC_GL4_GLItemsList_GetPLComponent_T_(string_OpenTK_Graphics_OpenGL4_ShaderType)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_GLItemsList_GetPLComponent_T_(string_OpenTK_Graphics_OpenGL4_ShaderType)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_GetPLComponent_T_(string_OpenTK_Graphics_OpenGL4_ShaderType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.ShaderType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glCreateShader.xhtml 'OpenTK.Graphics.OpenGL4.ShaderType')  
  
##### Returns
[T](GL4.GLItemsList#GLOFC.GL4.GLItemsList.GetPLComponent.T.(string.OpenTK.Graphics.OpenGL4.ShaderType).T 'GLOFC.GL4.GLItemsList.GetPLComponent&lt;T&gt;(string, OpenTK.Graphics.OpenGL4.ShaderType).T')  
  
<a name='GLOFC_GL4_GLItemsList_Last_T_(int)'></a>
***
### GLItemsList.Last&lt;T&gt;(int) Method
Find last of type, will except if does not exist 
```csharp
public T Last<T>(int c=1)
    where T : class;
```
##### Type parameters
<a name='GLOFC_GL4_GLItemsList_Last_T_(int)_T'></a>
`T`  
  
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Last_T_(int)_c'></a>
`c` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[T](GL4.GLItemsList#GLOFC.GL4.GLItemsList.Last.T.(int).T 'GLOFC.GL4.GLItemsList.Last&lt;T&gt;(int).T')  
  
<a name='GLOFC_GL4_GLItemsList_LastBuffer(int)'></a>
***
### GLItemsList.LastBuffer(int) Method
Find last buffer, will except if no buffer exists 
```csharp
public GLOFC.GL4.GLBuffer LastBuffer(int c=1);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_LastBuffer(int)_c'></a>
`c` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_NewArray(string)'></a>
***
### GLItemsList.NewArray(string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLVertexArray NewArray(string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewArray(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  
  
<a name='GLOFC_GL4_GLItemsList_NewAtomicBlock(int_string)'></a>
***
### GLItemsList.NewAtomicBlock(int, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLAtomicBlock NewAtomicBlock(int bindingindex, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewAtomicBlock(int_string)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewAtomicBlock(int_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock')  
  
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture___string)'></a>
***
### GLItemsList.NewBindlessTextureHandleBlock(int, IGLTexture[], string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLBindlessTextureHandleBlock NewBindlessTextureHandleBlock(int bindingpoint, GLOFC.GL4.IGLTexture[] textures, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture___string)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture___string)_textures'></a>
`textures` [IGLTexture](GL4.IGLTexture 'GLOFC.GL4.IGLTexture')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_GLOFC_GL4_IGLTexture___string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBindlessTextureHandleBlock](GL4.Textures.GLBindlessTextureHandleBlock 'GLOFC.GL4.Textures.GLBindlessTextureHandleBlock')  
  
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_string)'></a>
***
### GLItemsList.NewBindlessTextureHandleBlock(int, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLBindlessTextureHandleBlock NewBindlessTextureHandleBlock(int bindingpoint, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_string)_bindingpoint'></a>
`bindingpoint` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewBindlessTextureHandleBlock(int_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBindlessTextureHandleBlock](GL4.Textures.GLBindlessTextureHandleBlock 'GLOFC.GL4.Textures.GLBindlessTextureHandleBlock')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(bool_string)'></a>
***
### GLItemsList.NewBuffer(bool, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLBuffer NewBuffer(bool std430=true, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewBuffer(bool_string)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(bool_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint_string)'></a>
***
### GLItemsList.NewBuffer(int, bool, BufferUsageHint, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLBuffer NewBuffer(int size, bool std430=false, OpenTK.Graphics.OpenGL4.BufferUsageHint hint=OpenTK.Graphics.OpenGL4.BufferUsageHint.StaticDraw, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint_string)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint_string)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint_string)_hint'></a>
`hint` [OpenTK.Graphics.OpenGL4.BufferUsageHint](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBufferData.xhtml 'OpenTK.Graphics.OpenGL4.BufferUsageHint')  
  
<a name='GLOFC_GL4_GLItemsList_NewBuffer(int_bool_OpenTK_Graphics_OpenGL4_BufferUsageHint_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderCompute(string_object__)'></a>
***
### GLItemsList.NewShaderCompute(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Shaders.GLShaderCompute NewShaderCompute(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewShaderCompute(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderCompute(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLShaderCompute](GL4.Shaders.GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)'></a>
***
### GLItemsList.NewShaderPipeline(string, IGLPipelineComponentShader, IGLPipelineComponentShader) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Shaders.GLShaderPipeline NewShaderPipeline(string name, GLOFC.GL4.IGLPipelineComponentShader vertex, GLOFC.GL4.IGLPipelineComponentShader fragment);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_vertex'></a>
`vertex` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_GLOFC_GL4_IGLPipelineComponentShader_GLOFC_GL4_IGLPipelineComponentShader)_fragment'></a>
`fragment` [IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
##### Returns
[GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_object__)'></a>
***
### GLItemsList.NewShaderPipeline(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Shaders.GLShaderPipeline NewShaderPipeline(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderPipeline(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderStandard(string_object__)'></a>
***
### GLItemsList.NewShaderStandard(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Shaders.GLShaderStandard NewShaderStandard(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewShaderStandard(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewShaderStandard(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLShaderStandard](GL4.Shaders.GLShaderStandard 'GLOFC.GL4.Shaders.GLShaderStandard')  
  
<a name='GLOFC_GL4_GLItemsList_NewStorageBlock(int_bool_string)'></a>
***
### GLItemsList.NewStorageBlock(int, bool, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLStorageBlock NewStorageBlock(int bindingindex, bool std430=false, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewStorageBlock(int_bool_string)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewStorageBlock(int_bool_string)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLItemsList_NewStorageBlock(int_bool_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture1D(string_object__)'></a>
***
### GLItemsList.NewTexture1D(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLTexture1D NewTexture1D(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewTexture1D(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture1D(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLTexture1D](GL4.Textures.GLTexture1D 'GLOFC.GL4.Textures.GLTexture1D')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string)'></a>
***
### GLItemsList.NewTexture2D(string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLTexture2D NewTexture2D(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)'></a>
***
### GLItemsList.NewTexture2D(string, Bitmap, SizedInternalFormat, int, int, bool, ContentAlignment) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLTexture2D NewTexture2D(string name, System.Drawing.Bitmap bmp, OpenTK.Graphics.OpenGL4.SizedInternalFormat internalformat, int bitmipmaplevel=1, int genmipmaplevel=1, bool ownbitmaps=false, System.Drawing.ContentAlignment alignment=System.Drawing.ContentAlignment.TopLeft);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_internalformat'></a>
`internalformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_bitmipmaplevel'></a>
`bitmipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_genmipmaplevel'></a>
`genmipmaplevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_ownbitmaps'></a>
`ownbitmaps` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2D(string_System_Drawing_Bitmap_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int_int_bool_System_Drawing_ContentAlignment)_alignment'></a>
`alignment` [System.Drawing.ContentAlignment](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.ContentAlignment 'System.Drawing.ContentAlignment')  
  
##### Returns
[GLTexture2D](GL4.Textures.GLTexture2D 'GLOFC.GL4.Textures.GLTexture2D')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2DArray(string_object__)'></a>
***
### GLItemsList.NewTexture2DArray(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLTexture2DArray NewTexture2DArray(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewTexture2DArray(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture2DArray(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLTexture2DArray](GL4.Textures.GLTexture2DArray 'GLOFC.GL4.Textures.GLTexture2DArray')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture3D(string_object__)'></a>
***
### GLItemsList.NewTexture3D(string, object[]) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.Textures.GLTexture3D NewTexture3D(string name, params object[] cnst);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewTexture3D(string_object__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_GLItemsList_NewTexture3D(string_object__)_cnst'></a>
`cnst` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[GLTexture3D](GL4.Textures.GLTexture3D 'GLOFC.GL4.Textures.GLTexture3D')  
  
<a name='GLOFC_GL4_GLItemsList_NewUniformBlock(int_string)'></a>
***
### GLItemsList.NewUniformBlock(int, string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLUniformBlock NewUniformBlock(int bindingindex, string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewUniformBlock(int_string)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLItemsList_NewUniformBlock(int_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock')  
  
<a name='GLOFC_GL4_GLItemsList_NewVertexArray(string)'></a>
***
### GLItemsList.NewVertexArray(string) Method
Make a new entry of this type with an optional name 
```csharp
public GLOFC.GL4.GLVertexArray NewVertexArray(string name=null);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_NewVertexArray(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  
  
<a name='GLOFC_GL4_GLItemsList_PLShader(string)'></a>
***
### GLItemsList.PLShader(string) Method
Find by name this type, will except if not found or wrong type 
```csharp
public GLOFC.GL4.IGLPipelineComponentShader PLShader(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_PLShader(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[IGLPipelineComponentShader](GL4.IGLPipelineComponentShader 'GLOFC.GL4.IGLPipelineComponentShader')  
  
<a name='GLOFC_GL4_GLItemsList_SB(string)'></a>
***
### GLItemsList.SB(string) Method
Find by name this type, will except if not found or wrong type 
```csharp
public GLOFC.GL4.GLStorageBlock SB(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_SB(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
  
<a name='GLOFC_GL4_GLItemsList_Shader(string)'></a>
***
### GLItemsList.Shader(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public GLOFC.GL4.IGLProgramShader Shader(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Shader(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLItemsList_Tex(string)'></a>
***
### GLItemsList.Tex(string) Method
Find by name this type, will except if not found or wrong type 
```csharp
public GLOFC.GL4.Textures.GLTextureBase Tex(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_Tex(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLTextureBase](GL4.Textures.GLTextureBase 'GLOFC.GL4.Textures.GLTextureBase')  
  
<a name='GLOFC_GL4_GLItemsList_UB(string)'></a>
***
### GLItemsList.UB(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public GLOFC.GL4.GLUniformBlock UB(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_UB(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock')  
  
<a name='GLOFC_GL4_GLItemsList_VA(string)'></a>
***
### GLItemsList.VA(string) Method
Find by name this type, will except if not found or wrong type  
```csharp
public GLOFC.GL4.GLVertexArray VA(string name);
```
##### Parameters
<a name='GLOFC_GL4_GLItemsList_VA(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  
  
