##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLLayoutStandards Class
implements open GL standards on writing data to a GLBuffer.  
std140 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N.   
.. array alignment is vec4 for all, stride vec4.    
.. mat4 alignment is vec4  
std430 alignment: scalars are N, 2Vec = 2N, 3Vec = 4N, 4Vec = 4N.   
.. array alignment is same as scalar, stride is as per scalar  
```csharp
public abstract class GLLayoutStandards
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLLayoutStandards  

Derived  
&#8627; [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
***
# Constructors
<a name='GLOFC_GL4_GLLayoutStandards_GLLayoutStandards(bool)'></a>
***
### GLLayoutStandards.GLLayoutStandards(bool) Constructor
Select layout standard on construction 
```csharp
public GLLayoutStandards(bool std430=false);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_GLLayoutStandards(bool)_std430'></a>
`std430` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
***
# Fields
<a name='GLOFC_GL4_GLLayoutStandards_Mat4size'></a>
***
### GLLayoutStandards.Mat4size Field
Align Size of Matrix4 in bytes
```csharp
public const int Mat4size = 64;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_Vec2size'></a>
***
### GLLayoutStandards.Vec2size Field
Align Size of Vector2 in bytes 
```csharp
public const int Vec2size = 8;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_Vec3size'></a>
***
### GLLayoutStandards.Vec3size Field
Align Size of Vector3 in bytes for open gl (same as Vector4)
```csharp
public const int Vec3size = 16;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_Vec4size'></a>
***
### GLLayoutStandards.Vec4size Field
Align Size of Vector4 in bytes
```csharp
public const int Vec4size = 16;
```
##### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Properties
<a name='GLOFC_GL4_GLLayoutStandards_CurrentPos'></a>
***
### GLLayoutStandards.CurrentPos Property
Current position inside buffer
```csharp
public int CurrentPos { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_CurrentPtr'></a>
***
### GLLayoutStandards.CurrentPtr Property
Current IntPtr when using Read/Write
```csharp
public System.IntPtr CurrentPtr { get; set; }
```
##### Property Value
[System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')
  
<a name='GLOFC_GL4_GLLayoutStandards_IsAllocated'></a>
***
### GLLayoutStandards.IsAllocated Property
Has the buffer been allocated
```csharp
public bool IsAllocated { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLLayoutStandards_Left'></a>
***
### GLLayoutStandards.Left Property
Number of bytes left from CurrentPos in buffer
```csharp
public int Left { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_Length'></a>
***
### GLLayoutStandards.Length Property
Buffer Length
```csharp
public int Length { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_GLLayoutStandards_NotAllocated'></a>
***
### GLLayoutStandards.NotAllocated Property
Is the buffer not allocated
```csharp
public bool NotAllocated { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLLayoutStandards_Positions'></a>
***
### GLLayoutStandards.Positions Property
List of positions, one for each Fill
```csharp
public System.Collections.Generic.List<int> Positions { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_GLLayoutStandards_Std430'></a>
***
### GLLayoutStandards.Std430 Property
In Std430 mode (true) or 130 (false)
```csharp
public bool Std430 { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_GLLayoutStandards_Tags'></a>
***
### GLLayoutStandards.Tags Property
List of tags for each position 
```csharp
public System.Collections.Generic.List<object> Tags { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
***
# Methods
<a name='GLOFC_GL4_GLLayoutStandards_AddPosition(int)'></a>
***
### GLLayoutStandards.AddPosition(int) Method
Add a new position manually
```csharp
public void AddPosition(int pos);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_AddPosition(int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLLayoutStandards_AddTag(object)'></a>
***
### GLLayoutStandards.AddTag(object) Method
Add a tag 
```csharp
public void AddTag(object tag);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_AddTag(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
<a name='GLOFC_GL4_GLLayoutStandards_AlignArray(int_int)'></a>
***
### GLLayoutStandards.AlignArray(int, int) Method
Get the offset into buffer for an array of this element size and data size (count*size)
```csharp
protected int AlignArray(int elementsize, int datasize);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_AlignArray(int_int)_elementsize'></a>
`elementsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLLayoutStandards_AlignArray(int_int)_datasize'></a>
`datasize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLLayoutStandards_AlignArrayPtr(int_int)'></a>
***
### GLLayoutStandards.AlignArrayPtr(int, int) Method
Get a Array pointer aligned on this element size and count
```csharp
protected System.Tuple<System.IntPtr,int> AlignArrayPtr(int elementsize, int count);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_AlignArrayPtr(int_int)_elementsize'></a>
`elementsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLLayoutStandards_AlignArrayPtr(int_int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
  
<a name='GLOFC_GL4_GLLayoutStandards_AlignScalarPtr(int)'></a>
***
### GLLayoutStandards.AlignScalarPtr(int) Method
Get a scalar pointer aligned on this scalar size
```csharp
protected System.IntPtr AlignScalarPtr(int scalarsize);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_AlignScalarPtr(int)_scalarsize'></a>
`scalarsize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/System.IntPtr 'System.IntPtr')  
  
<a name='GLOFC_GL4_GLLayoutStandards_LeftAfterAlign(int)'></a>
***
### GLLayoutStandards.LeftAfterAlign(int) Method
Number of bytes left in buffer from CurrentPos after aligning to this size
```csharp
public int LeftAfterAlign(int size);
```
##### Parameters
<a name='GLOFC_GL4_GLLayoutStandards_LeftAfterAlign(int)_size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLLayoutStandards_ResetPositions()'></a>
***
### GLLayoutStandards.ResetPositions() Method
Clear position list 
```csharp
public void ResetPositions();
```
  
