##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Bitmaps](GLOFC-Class-List#GLOFC_GL4_Bitmaps 'GLOFC.GL4.Bitmaps')
***
### GLBitmaps Class
Class can hold varying number of bitmaps, all of the same size, each can be rotated/sized/lookat individually.  
can be alpha blended either by distance in or out. See GLPLVertexShaderQuadTextureWithMatrixTranslation  
You can delete by tag name or clear all  
you can add/remove by generation  
Holds as many text bitmaps as you need, it will grow to fit. It won't shrink, but it will reuse deleted slot.  
```csharp
public class GLBitmaps :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLBitmaps  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)'></a>
***
### GLBitmaps.GLBitmaps(string, GLRenderProgramSortedList, Size, int, SizedInternalFormat, bool, bool, int, bool) Constructor
Constructor  
```csharp
public GLBitmaps(string name, GLOFC.GL4.GLRenderProgramSortedList rlist, System.Drawing.Size bitmapsize, int mipmaplevels=3, OpenTK.Graphics.OpenGL4.SizedInternalFormat textureformat=OpenTK.Graphics.OpenGL4.SizedInternalFormat.Rgba8, bool cullface=true, bool depthtest=true, int maxpergroup=int.MaxValue, bool yfixed=false);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of bitmap collection
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_rlist'></a>
`rlist` [GLRenderProgramSortedList](GL4.GLRenderProgramSortedList 'GLOFC.GL4.GLRenderProgramSortedList')  
Render list to draw into
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_bitmapsize'></a>
`bitmapsize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Bit map size
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_mipmaplevels'></a>
`mipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Mip map levels
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_textureformat'></a>
`textureformat` [OpenTK.Graphics.OpenGL4.SizedInternalFormat](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glTexStorage2D.xhtml 'OpenTK.Graphics.OpenGL4.SizedInternalFormat')  
Texture format of bitmaps
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_cullface'></a>
`cullface` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to cull face
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_depthtest'></a>
`depthtest` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to depth test
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_maxpergroup'></a>
`maxpergroup` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum number of bitmaps per group
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GLBitmaps(string_GLOFC_GL4_GLRenderProgramSortedList_System_Drawing_Size_int_OpenTK_Graphics_OpenGL4_SizedInternalFormat_bool_bool_int_bool)_yfixed'></a>
`yfixed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Set true to fix Y co-ord externally
  
  
***
# Properties
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_BitmapSize'></a>
***
### GLBitmaps.BitmapSize Property
Bit map size
```csharp
public System.Drawing.Size BitmapSize { get; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_CurrentGeneration'></a>
***
### GLBitmaps.CurrentGeneration Property
Current generation of bitmaps
```csharp
public uint CurrentGeneration { get; set; }
```
##### Property Value
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Enable'></a>
***
### GLBitmaps.Enable Property
Enable or disable this bitmap set
```csharp
public virtual bool Enable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Name'></a>
***
### GLBitmaps.Name Property
Name of bitmap set
```csharp
public string Name { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_TagCount'></a>
***
### GLBitmaps.TagCount Property
Number of tags
```csharp
public int TagCount { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)'></a>
***
### GLBitmaps.Add(object, string, Font, Color, Color, Vector3, Vector3, Vector3, StringFormat, float, bool, bool, float, float, bool) Method
Add text, tag may be null (but then you won't be able to find it!)  
text is made into a local bitmap, reused per write, so we don't have lots of bitmaps hanging around  
```csharp
public void Add(object tag, string text, System.Drawing.Font font, System.Drawing.Color forecolor, System.Drawing.Color backcolor, OpenTK.Vector3 worldpos, OpenTK.Vector3 size, OpenTK.Vector3 rotationradians, System.Drawing.StringFormat textformat=null, float backscale=1f, bool rotatetoviewer=false, bool rotateelevation=false, float alphafadescalar=0f, float alphafadepos=0f, bool visible=true);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
Tag for this bitmap, may be null
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore color
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_backcolor'></a>
`backcolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Back color
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_worldpos'></a>
`worldpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Position of bitmap in world
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_size'></a>
`size` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Size to draw bitmap in world. Note if Y and Z are zero, then Z is set to same ratio to width as bitmap
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_rotationradians'></a>
`rotationradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Rotation of bitmap (ignored if rotates below are on)
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Text format to use to write text
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Backscale for background to produce a graduated background
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_rotatetoviewer'></a>
`rotatetoviewer` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate to viewer in azimuth
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate to viewer in elevation
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_alphafadescalar'></a>
`alphafadescalar` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha Fade scalar on distance
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_alphafadepos'></a>
`alphafadepos` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha fade distance. Negative for fade in, positive for fade out 
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_string_System_Drawing_Font_System_Drawing_Color_System_Drawing_Color_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_System_Drawing_StringFormat_float_bool_bool_float_float_bool)_visible'></a>
`visible` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if visible on start
  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)'></a>
***
### GLBitmaps.Add(object, Bitmap, int, Vector3, Vector3, Vector3, bool, bool, float, float, bool, bool) Method
Add a bitmap to the collection.  
```csharp
public virtual System.Tuple<int,int,int> Add(object tag, System.Drawing.Bitmap bmp, int bmpmipmaplevels, OpenTK.Vector3 worldpos, OpenTK.Vector3 size, OpenTK.Vector3 rotationradians, bool rotatetoviewer=false, bool rotateelevation=false, float alphafadescalar=0f, float alphafadepos=0f, bool ownbitmap=false, bool visible=true);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
Tag for this bitmap, may be null
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_bmpmipmaplevels'></a>
`bmpmipmaplevels` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The bitmap mip map levels
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_worldpos'></a>
`worldpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Position of bitmap in world
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_size'></a>
`size` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Size to draw bitmap in world.
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_rotationradians'></a>
`rotationradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Rotation of bitmap (ignored if rotates below are on)
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_rotatetoviewer'></a>
`rotatetoviewer` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate to viewer in azimuth
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to rotate to viewer in elevation
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_alphafadescalar'></a>
`alphafadescalar` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha Fade scalar on distance
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_alphafadepos'></a>
`alphafadepos` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Alpha fade distance. Negative for fade in, positive for fade out 
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_ownbitmap'></a>
`ownbitmap` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Add(object_System_Drawing_Bitmap_int_OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_bool_bool_float_float_bool_bool)_visible'></a>
`visible` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if visible on start
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Clear()'></a>
***
### GLBitmaps.Clear() Method
Clear all bitmaps
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Dispose()'></a>
***
### GLBitmaps.Dispose() Method
Dispose of the bitmaps
```csharp
public virtual void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Exist(object)'></a>
***
### GLBitmaps.Exist(object) Method
Does tag exist?
```csharp
public bool Exist(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Exist(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GetMatrix(object)'></a>
***
### GLBitmaps.GetMatrix(object) Method
Get the matrix of the tag. A zero matrix if not there
```csharp
public OpenTK.Matrix4 GetMatrix(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GetMatrix(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GetWorldPos(object)'></a>
***
### GLBitmaps.GetWorldPos(object) Method
Get the world position of a tag. Zero if not there
```csharp
public OpenTK.Vector3 GetWorldPos(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_GetWorldPos(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Remove(object)'></a>
***
### GLBitmaps.Remove(object) Method
Remove entry associated with this tag
```csharp
public bool Remove(object tag);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_Remove(object)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)'></a>
***
### GLBitmaps.RemoveGeneration(uint, HashSet&lt;object&gt;) Method
Remove generation X from list, excepting these tags
```csharp
public uint RemoveGeneration(uint removegenerationbelow, System.Collections.Generic.HashSet<object> keeplist=null);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)_removegenerationbelow'></a>
`removegenerationbelow` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_RemoveGeneration(uint_System_Collections_Generic_HashSet_object_)_keeplist'></a>
`keeplist` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
  
##### Returns
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetVisiblityRotation(object_bool_bool_bool)'></a>
***
### GLBitmaps.SetVisiblityRotation(object, bool, bool, bool) Method
Set visibility and rotation parameters for this tag, true if found
```csharp
public bool SetVisiblityRotation(object tag, bool onoff, bool rotatetoviewer=false, bool rotateelevation=false);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetVisiblityRotation(object_bool_bool_bool)_tag'></a>
`tag` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetVisiblityRotation(object_bool_bool_bool)_onoff'></a>
`onoff` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetVisiblityRotation(object_bool_bool_bool)_rotatetoviewer'></a>
`rotatetoviewer` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetVisiblityRotation(object_bool_bool_bool)_rotateelevation'></a>
`rotateelevation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetY(float)'></a>
***
### GLBitmaps.SetY(float) Method
Set Y if using Y hold
```csharp
public void SetY(float y);
```
##### Parameters
<a name='GLOFC_GL4_Bitmaps_GLBitmaps_SetY(float)_y'></a>
`y` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
  
