##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLDataBlock Class
GLDataBlock extends a GLBuffer and allows it to bind to a binding index   
```csharp
public abstract class GLDataBlock : GLOFC.GL4.GLBuffer
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; GLDataBlock  

Derived  
&#8627; [GLAtomicBlock](GL4.GLAtomicBlock 'GLOFC.GL4.GLAtomicBlock')  
&#8627; [GLStorageBlock](GL4.GLStorageBlock 'GLOFC.GL4.GLStorageBlock')  
&#8627; [GLUniformBlock](GL4.GLUniformBlock 'GLOFC.GL4.GLUniformBlock')  
&#8627; [GLBindlessTextureHandleBlock](GL4.Textures.GLBindlessTextureHandleBlock 'GLOFC.GL4.Textures.GLBindlessTextureHandleBlock')  
***
# Constructors
<a name='GLOFC_GL4_GLDataBlock_GLDataBlock(int_bool_OpenTK_Graphics_OpenGL4_BufferRangeTarget)'></a>
***
### GLDataBlock.GLDataBlock(int, bool, BufferRangeTarget) Constructor
Construct and bind to binding index on target
```csharp
public GLDataBlock(int bindingindex, bool std430, OpenTK.Graphics.OpenGL4.BufferRangeTarget tgr);
```
##### Parameters
<a name='GLOFC_GL4_GLDataBlock_GLDataBlock(int_bool_OpenTK_Graphics_OpenGL4_BufferRangeTarget)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLDataBlock_GLDataBlock(int_bool_OpenTK_Graphics_OpenGL4_BufferRangeTarget)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLDataBlock_GLDataBlock(int_bool_OpenTK_Graphics_OpenGL4_BufferRangeTarget)_tgr'></a>
`tgr` [OpenTK.Graphics.OpenGL4.BufferRangeTarget](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMapBufferRange.xhtml 'OpenTK.Graphics.OpenGL4.BufferRangeTarget')  
  
  
***
# Properties
<a name='GLOFC_GL4_GLDataBlock_BindingIndex'></a>
***
### GLDataBlock.BindingIndex Property
Binding index
```csharp
public int BindingIndex { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
