##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLStorageBlock Class
Storage blocks - std140 and 430. Writable. Can perform Atomics.  Storage blocks are global across shaders.  IDs really need to be unique or you will have to rebind   
```csharp
public class GLStorageBlock : GLOFC.GL4.GLDataBlock
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLLayoutStandards](GLOFC_GL4_GLLayoutStandards 'GLOFC.GL4.GLLayoutStandards') &#129106; [GLBuffer](GLOFC_GL4_GLBuffer 'GLOFC.GL4.GLBuffer') &#129106; [GLDataBlock](GLOFC_GL4_GLDataBlock 'GLOFC.GL4.GLDataBlock') &#129106; GLStorageBlock  
***
# Constructors
<a name='GLOFC_GL4_GLStorageBlock_GLStorageBlock(int_bool)'></a>
***
### GLStorageBlock.GLStorageBlock(int, bool) Constructor
Construct and bind to binding index
```csharp
public GLStorageBlock(int bindingindex, bool std430=false);
```
##### Parameters
<a name='GLOFC_GL4_GLStorageBlock_GLStorageBlock(int_bool)_bindingindex'></a>
`bindingindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLStorageBlock_GLStorageBlock(int_bool)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
