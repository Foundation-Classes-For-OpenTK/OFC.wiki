##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Buffers](GLOFC-Class-List#GLOFC_GL4_Buffers 'GLOFC.GL4.Buffers')
***
### GLObjectsWithLabels Class
Class holds a set of objects, with labels underneath them  
It uses a GLVertexBufferIndirect to hold a vertex buffer and indirect commands, with multiple textures supplied to the shader  
The object drawn is defined by its objectshader, and its model vertices are in objectbuffer (start of) of objectlength  
Object shader will get vertex attribute 0 = objectbuffer vector4s, and vertex 1 = worldpositions of items added (instance divided)  
use with text shader GLShaderPipeline(new GLPLVertexShaderQuadTextureWithMatrixTranslation(), new GLPLFragmentShaderTexture2DIndexedMulti(0,0,true, texunitspergroup));  
multiple textures can be bound to carry the text labels, the number given by textures, limited by opengl texture limit per fragment shader(GetMaxTextureDepth())  
that gives the number of objects that can be produced   
```csharp
public class GLObjectsWithLabels :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLObjectsWithLabels  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Blocks'></a>
***
### GLObjectsWithLabels.Blocks Property
How many blocks allocated
```csharp
public int Blocks { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_BlocksRemoved'></a>
***
### GLObjectsWithLabels.BlocksRemoved Property
How many blocks removed
```csharp
public int BlocksRemoved { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Emptied'></a>
***
### GLObjectsWithLabels.Emptied Property
Is the system empty? 
```csharp
public bool Emptied { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_LabelSize'></a>
***
### GLObjectsWithLabels.LabelSize Property
Label size of bitmap
```csharp
public System.Drawing.Size LabelSize { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_ObjectRenderer'></a>
***
### GLObjectsWithLabels.ObjectRenderer Property
The object renderer for this set 
```csharp
public GLOFC.GL4.GLRenderableItem ObjectRenderer { get; set; }
```
##### Property Value
[GLRenderableItem](GL4.GLRenderableItem 'GLOFC.GL4.GLRenderableItem')
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_TextRenderer'></a>
***
### GLObjectsWithLabels.TextRenderer Property
The text renderer for this set 
```csharp
public GLOFC.GL4.GLRenderableItem TextRenderer { get; set; }
```
##### Property Value
[GLRenderableItem](GL4.GLRenderableItem 'GLOFC.GL4.GLRenderableItem')
  
***
# Methods
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)'></a>
***
### GLObjectsWithLabels.Add(Vector4[], Matrix4[], Bitmap[], List&lt;BlockRef&gt;, int, int) Method
Add an set of bitmaps and objects to the draw  
```csharp
public int Add(OpenTK.Vector4[] worldpositions, OpenTK.Matrix4[] matrix, System.Drawing.Bitmap[] bitmaps, System.Collections.Generic.List<GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef> blocklist, int pos=0, int arraylength=-1);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_worldpositions'></a>
`worldpositions` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector array of worldpositions for each object
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_matrix'></a>
`matrix` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of matrix giving information for positioning each label
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_bitmaps'></a>
`bitmaps` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of bitmaps for labels associated with each object. Bitmaps are owned by caller
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_blocklist'></a>
`blocklist` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[BlockRef](GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
Block list to update
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array to start processing from
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___OpenTK_Matrix4___System_Drawing_Bitmap___System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef__int_int)_arraylength'></a>
`arraylength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Amount to use in the array, or -1 for all
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Returns -1 all added, else the pos where it failed on
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)'></a>
***
### GLObjectsWithLabels.Add(Vector4[], string[], Font, Color, Color, Vector3, Vector3, bool, bool, StringFormat, float, Vector3, List&lt;BlockRef&gt;) Method
Add an set of text labels and objects to the draw  
```csharp
public int Add(OpenTK.Vector4[] worldpositions, string[] text, System.Drawing.Font font, System.Drawing.Color forecolor, System.Drawing.Color backcolor, OpenTK.Vector3 size, OpenTK.Vector3 rotationradians, bool rotatetoviewer, bool rotateelevation, System.Drawing.StringFormat textformat, float backscale, OpenTK.Vector3 textoffset, System.Collections.Generic.List<GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef> blocklist);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_worldpositions'></a>
`worldpositions` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector array of worldpositions for each object
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Text array of text for each object
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Text font
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Text fore color
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_backcolor'></a>
`backcolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Text back color
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_size'></a>
`size` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
World size of object
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_rotationradians'></a>
`rotationradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Rotation of object (ignored if rotateto are on)
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_rotatetoviewer'></a>
`rotatetoviewer` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate in azimuth to viewer
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate in elevation to viewer
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Text format
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Scale the back color
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_textoffset'></a>
`textoffset` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Offset of text relative to world position
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Add(OpenTK_Vector4___string___System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_bool_bool_System_Drawing_StringFormat_float_OpenTK_Vector3_System_Collections_Generic_List_GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef_)_blocklist'></a>
`blocklist` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[BlockRef](GLOFC_GL4_Buffers_GLObjectsWithLabels_BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
Block list to update
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Returns position where it stopped, or -1 if all added
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)'></a>
***
### GLObjectsWithLabels.Create(int, int, int, GLBuffer, int, GLRenderState, PrimitiveType, Size, GLRenderState, SizedInternalFormat, int) Method
Creator of this draw set   
```csharp
public System.Tuple<GLOFC.GL4.GLRenderableItem,GLOFC.GL4.GLRenderableItem> Create(int textures, int estimateditemspergroup, int mingroups, GLOFC.GL4.GLBuffer objectbuffer, int objectvertexes, GLOFC.GL4.GLRenderState objrc, OpenTK.Graphics.OpenGL4.PrimitiveType objpt, System.Drawing.Size texturesize, GLOFC.GL4.GLRenderState textrc, OpenTK.Graphics.OpenGL4.SizedInternalFormat textureformat, int debuglimittexture=0);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textures'></a>
`textures` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of 2D textures to allow maximum (limited by GL)
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_estimateditemspergroup'></a>
`estimateditemspergroup` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Estimated objects per group, this adds on vertext buffer space to allow for mat4 alignment. Smaller means more allowance.
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_mingroups'></a>
`mingroups` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Minimum groups to have
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objectbuffer'></a>
`objectbuffer` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
Object buffer to use
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objectvertexes'></a>
`objectvertexes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of object vertexes
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objrc'></a>
`objrc` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
The object render state control
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_objpt'></a>
`objpt` [OpenTK.Graphics.OpenGL4.PrimitiveType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glDrawElements.xhtml 'OpenTK.Graphics.OpenGL4.PrimitiveType')  
The object draw primitive type
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_texturesize'></a>
`texturesize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
The size of the label
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textrc'></a>
`textrc` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
The text render state
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_textureformat'></a>
`textureformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
The texture format for the text
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Create(int_int_int_GLOFC_GL4_GLBuffer_int_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_PrimitiveType_System_Drawing_Size_GLOFC_GL4_GLRenderState_OpenTK_Graphics_OpenGL4_SizedInternalFormat_int)_debuglimittexture'></a>
`debuglimittexture` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
For debug, set this to limit maximum number of entries. 0 = off
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[GLRenderableItem](GLOFC_GL4_GLRenderableItem 'GLOFC.GL4.GLRenderableItem')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[GLRenderableItem](GLOFC_GL4_GLRenderableItem 'GLOFC.GL4.GLRenderableItem')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Dispose()'></a>
***
### GLObjectsWithLabels.Dispose() Method
Dispose of set
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)'></a>
***
### GLObjectsWithLabels.Find(GLShaderPipeline, GLRenderState, Point, Size) Method
Find object on screen  
```csharp
public System.Tuple<int,int> Find(GLOFC.GL4.Shaders.GLShaderPipeline findshader, GLOFC.GL4.GLRenderState glstate, System.Drawing.Point pos, System.Drawing.Size size);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_findshader'></a>
`findshader` [GLShaderPipeline](GL4.Shaders.GLShaderPipeline 'GLOFC.GL4.Shaders.GLShaderPipeline')  
The shader to use for the find
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_glstate'></a>
`glstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
Render state
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_pos'></a>
`pos` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Position on screen of find point
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Find(GLOFC_GL4_Shaders_GLShaderPipeline_GLOFC_GL4_GLRenderState_System_Drawing_Point_System_Drawing_Size)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Screen size
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
Return block list render group and index into it, or null
  
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Remove(int)'></a>
***
### GLObjectsWithLabels.Remove(int) Method
Remove entry 
```csharp
public bool Remove(int i);
```
##### Parameters
<a name='GLOFC_GL4_Buffers_GLObjectsWithLabels_Remove(int)_i'></a>
`i` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  

***
# Classes
| Classes | |
| :--- | :--- |
| [GLObjectsWithLabels.BlockRef](GL4.Buffers.GLObjectsWithLabels.BlockRef 'GLOFC.GL4.Buffers.GLObjectsWithLabels.BlockRef') | Block information for a object  |
