##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Buffers](GLOFC-Class-List#GLOFC_GL4_Buffers 'GLOFC.GL4.Buffers')
***
### GLSetOfObjectsWithLabels Class
Set of GLObjectWithLabels  
Add and remove blocks of tagged objects, will clean up empty OWL when required  
```csharp
public class GLSetOfObjectsWithLabels :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLSetOfObjectsWithLabels  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLSetOfObjectsWithLabels.GLSetOfObjectsWithLabels(string, GLRenderProgramSortedList, int, int, int, IGLProgramShader, GLBuffer, int, GLRenderState, PrimitiveType, IGLProgramShader, Size, GLRenderState, SizedInternalFormat, int) Constructor
Constructor  
```csharp
public GLSetOfObjectsWithLabels(string name, GLOFC.GL4.GLRenderProgramSortedList rlist, int textures, int estimateditemspergroup, int mingroups, GLOFC.GL4.IGLProgramShader objectshader, GLOFC.GL4.GLBuffer objectbuffer, int objectvertexes, GLOFC.GL4.GLRenderState objrc, OpenTK.Graphics.OpenGL4.PrimitiveType objpt, GLOFC.GL4.IGLProgramShader textshader, System.Drawing.Size texturesize, GLOFC.GL4.GLRenderState textrc, OpenTK.Graphics.OpenGL4.SizedInternalFormat textureformat, int debuglimittexturedepth=0);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of set
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_rlist'></a>
`rlist` [GLRenderProgramSortedList](GL4.GLRenderProgramSortedList 'GLOFC.GL4.GLRenderProgramSortedList')  
Render list to draw into
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textures'></a>
`textures` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of 2D textures to allow maximum (limited by GL)
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_estimateditemspergroup'></a>
`estimateditemspergroup` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Estimated objects per group, this adds on vertext buffer space to allow for mat4 alignment. Smaller means more allowance.
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_mingroups'></a>
`mingroups` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Minimum number of groups
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objectshader'></a>
`objectshader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
Shader for objects
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objectbuffer'></a>
`objectbuffer` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
Object buffer to use
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objectvertexes'></a>
`objectvertexes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of object vertexes
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objrc'></a>
`objrc` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
The object render state control
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objpt'></a>
`objpt` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glDrawElements.xhtml 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
The object draw primitive type
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textshader'></a>
`textshader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
Text shader for labels
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_texturesize'></a>
`texturesize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
The size of the label
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textrc'></a>
`textrc` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
The text render state
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textureformat'></a>
`textureformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
The texture format for the text
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_GLSetOfObjectsWithLabels(string_GLOFC_GL4_GLRenderProgramSortedList_int_int_int_GLOFC_GL4_IGLProgramShader_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_GLOFC_GL4_IGLProgramShader_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_debuglimittexturedepth'></a>
`debuglimittexturedepth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
For debug, set this to limit maximum number of entries. 0 = off
  
  
***
# Properties
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_BlockList'></a>
***
### GLSetOfObjectsWithLabels.BlockList Property
The block list, giving information on all objects stored within the system 
```csharp
public System.Collections.Generic.List<System.Collections.Generic.List<GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef>> BlockList { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[BlockRef](GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Count'></a>
***
### GLSetOfObjectsWithLabels.Count Property
Number of sets 
```csharp
public int Count { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_LabelSize'></a>
***
### GLSetOfObjectsWithLabels.LabelSize Property
Text label size
```csharp
public System.Drawing.Size LabelSize { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Objects'></a>
***
### GLSetOfObjectsWithLabels.Objects Property
Number of objects 
```csharp
public int Objects { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_TagsToBlocks'></a>
***
### GLSetOfObjectsWithLabels.TagsToBlocks Property
Tag to block entry list 
```csharp
public System.Collections.Generic.Dictionary<object,System.Collections.Generic.List<GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef>> TagsToBlocks { get; set; }
```
##### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[BlockRef](GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_UserData'></a>
***
### GLSetOfObjectsWithLabels.UserData Property
User data, referenced by Tag 
```csharp
public System.Collections.Generic.Dictionary<object,object> UserData { get; set; }
```
##### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
***
# Methods
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)'></a>
***
### GLSetOfObjectsWithLabels.Add(object, object, Vector4[], Matrix4[], Bitmap[], int, int) Method
Add a set of objects and text to the sets   
```csharp
public void Add(object tag, object usertag, OpenTK.Vector4[] worldpositions, OpenTK.Matrix4[] matrix, System.Drawing.Bitmap[] bitmaps, int pos=0, int arraylength=-1);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
tag should be unique (if not, it won't complain)
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_usertag'></a>
`usertag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
usertag is indexed by tag and is any user data the user wants to store against a tag
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_worldpositions'></a>
`worldpositions` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector array of worldpositions for each object
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of matrix giving information for positioning each label
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_bitmaps'></a>
`bitmaps` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of bitmaps for labels associated with each object. Bitmaps are owned by caller
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array to start processing from
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_arraylength'></a>
`arraylength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Amount to use in the array, or -1 for all
  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)'></a>
***
### GLSetOfObjectsWithLabels.Add(object, Vector4[], Matrix4[], Bitmap[], int, int) Method
Add a set of objects and text to the sets   
```csharp
public void Add(object tag, OpenTK.Vector4[] worldpositions, OpenTK.Matrix4[] matrix, System.Drawing.Bitmap[] bitmaps, int pos=0, int arraylength=-1);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
tag should be unique (if not, it won't complain)
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_worldpositions'></a>
`worldpositions` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector array of worldpositions for each object
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of matrix giving information for positioning each label
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_bitmaps'></a>
`bitmaps` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of bitmaps for labels associated with each object. Bitmaps are owned by caller
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array to start processing from
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Add(object_OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___int_int)_arraylength'></a>
`arraylength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Amount to use in the array, or -1 for all
  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Clear()'></a>
***
### GLSetOfObjectsWithLabels.Clear() Method
Remove All 
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Dispose()'></a>
***
### GLSetOfObjectsWithLabels.Dispose() Method
Dispose of this set
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)'></a>
***
### GLSetOfObjectsWithLabels.Find(GLShaderPipeline, GLRenderState, Point, Size) Method
Find object on screen  
```csharp
public System.Tuple<int,int,int,float> Find(GLOFC.GL4.Shaders.GLShaderPipeline findshader, GLOFC.GL4.GLRenderState glstate, System.Drawing.Point pos, System.Drawing.Size size);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_findshader'></a>
`findshader` [GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
The shader to use for the find
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_glstate'></a>
`glstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
Render state
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_pos'></a>
`pos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Position on screen of find point
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Screen size
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')  
Return tuple of set, render group, render index in group, z of find, or null
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_FindBlock(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)'></a>
***
### GLSetOfObjectsWithLabels.FindBlock(GLShaderPipeline, GLRenderState, Point, Size) Method
Find object on screen  
```csharp
public System.Tuple<System.Collections.Generic.List<GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef>,int,int,int,float> FindBlock(GLOFC.GL4.Shaders.GLShaderPipeline findshader, GLOFC.GL4.GLRenderState glstate, System.Drawing.Point pos, System.Drawing.Size size);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_FindBlock(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_findshader'></a>
`findshader` [GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
The shader to use for the find
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_FindBlock(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_glstate'></a>
`glstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
Render state
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_FindBlock(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_pos'></a>
`pos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Position on screen of find point
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_FindBlock(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Screen size
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[BlockRef](GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-5 'System.Tuple`5')  
Returns null, or   
             item1 = return the list of blocks  
             item2 = the found block  
             item3 = the index within that found block  
             item4 = the total index into the data (summed up)  
             item5 = the z of the find  
            
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Remove(object)'></a>
***
### GLSetOfObjectsWithLabels.Remove(object) Method
remove a specific tag 
```csharp
public bool Remove(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_Remove(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_RemoveOldest(int)'></a>
***
### GLSetOfObjectsWithLabels.RemoveOldest(int) Method
Remove the oldest N blocks
```csharp
public void RemoveOldest(int n);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_RemoveOldest(int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_RemoveUntil(int)'></a>
***
### GLSetOfObjectsWithLabels.RemoveUntil(int) Method
Remove until object count is less than count
```csharp
public void RemoveUntil(int count);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_RemoveUntil(int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_ReserveTag(object)'></a>
***
### GLSetOfObjectsWithLabels.ReserveTag(object) Method
Reserve a tag, which can be added later 
```csharp
public void ReserveTag(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLSetOfObjectsWithLabels_ReserveTag(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
