##### [GLOFC](Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](Class-List#GLOFC.GL4.ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLShapeObjectFactory Class
Shade factory for lines  
```csharp
public static class GLShapeObjectFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLShapeObjectFactory  
***
# Properties
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_TexQuadCCW'></a>
***
### GLShapeObjectFactory.TexQuadCCW Property
A Tex Quad (--,+-,++,-+) anticlockwise winding
```csharp
public static OpenTK.Vector2[] TexQuadCCW { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_TexQuadCW'></a>
***
### GLShapeObjectFactory.TexQuadCW Property
A Tex Quad (-+,++,+-,--) clockwise winding
```csharp
public static OpenTK.Vector2[] TexQuadCW { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_TexTriStripQuad'></a>
***
### GLShapeObjectFactory.TexTriStripQuad Property
A Tex Tri strip Quad (-+,++,--,+-)   
           Pair this with CreateQuadTriStrip to make a quad surface for 3.1+
```csharp
public static OpenTK.Vector2[] TexTriStripQuad { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_TexTriStripQuadInv'></a>
***
### GLShapeObjectFactory.TexTriStripQuadInv Property
A Tex Tri strip Quad inverted (--,+-,-+,++) winding
```csharp
public static OpenTK.Vector2[] TexTriStripQuadInv { get; set; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)'></a>
***
### GLShapeObjectFactory.CreateBox(float, float, float, Vector3, Nullable&lt;Vector3&gt;) Method
Create a box using lines  
```csharp
public static OpenTK.Vector4[] CreateBox(float width, float depth, float height, OpenTK.Vector3 pos, System.Nullable<OpenTK.Vector3> rotationradians=null);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Box width
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)_depth'></a>
`depth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Box depth
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Box height
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)_pos'></a>
`pos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Position of box in world
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateBox(float_float_float_OpenTK_Vector3_System_Nullable_OpenTK_Vector3_)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any box rotation
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of points of the box
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateLines(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_int)'></a>
***
### GLShapeObjectFactory.CreateLines(Vector3, Vector3, Vector3, int) Method
Create lines  
```csharp
public static OpenTK.Vector4[] CreateLines(OpenTK.Vector3 startpos, OpenTK.Vector3 endpos, OpenTK.Vector3 offset, int lines);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateLines(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_int)_startpos'></a>
`startpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Start position vector
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateLines(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_int)_endpos'></a>
`endpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
End position vector
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateLines(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_int)_offset'></a>
`offset` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Offset to add to start/end after each line
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateLines(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3_int)_lines'></a>
`lines` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of lines
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Line start/end points
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)'></a>
***
### GLShapeObjectFactory.CreateQuad(float, float, Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;, float, bool) Method
Create a Quad (--,+-,++,-+) winding anticlockwise  
```csharp
public static OpenTK.Vector4[] CreateQuad(float width, float height, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null, float scale=1f, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Height required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any rotation
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
World position
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Any sizing for both axis
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Counter clock wise winding
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Quad
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)'></a>
***
### GLShapeObjectFactory.CreateQuad(float, int, int, Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;, float, bool) Method
Create Quad for bitmaps, scaling height to bitmap height/width ratio. (--,+-,++,-+) winding anticlockwise  
```csharp
public static OpenTK.Vector4[] CreateQuad(float width, int bitmapwidth, int bitmapheight, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null, float scale=1f, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_bitmapwidth'></a>
`bitmapwidth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of bitmap
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_bitmapheight'></a>
`bitmapheight` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of bitmap
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any rotation
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
World position
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Any sizing for both axis
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Counter clock wise winding
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Quad
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)'></a>
***
### GLShapeObjectFactory.CreateQuad(float, Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;, float, bool) Method
Create Square Quad (--,+-,++,-+) winding anticlockwise  
```csharp
public static OpenTK.Vector4[] CreateQuad(float widthheight, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null, float scale=1f, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_widthheight'></a>
`widthheight` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width and Height required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any rotation
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
World position
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Any sizing for both axis
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuad(float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Counter clock wise winding
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Quad
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)'></a>
***
### GLShapeObjectFactory.CreateQuadTriStrip(float, float, Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;, float, bool) Method
Create a Quad (--,+-,-+,++) for tristrips. Use TexTriStripQuad for tex co-ordinates  
```csharp
public static OpenTK.Vector4[] CreateQuadTriStrip(float width, float height, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null, float scale=1f, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Height required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any rotation
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
World position
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Any sizing for both axis
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_float_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Counter clock wise winding
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Quad Tri Strip
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)'></a>
***
### GLShapeObjectFactory.CreateQuadTriStrip(float, int, int, Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;, float, bool) Method
Create Quad (--,+-,-+,++) for tristrips for bitmaps, scaling height to bitmap height/width ratio. (--,+-,++,-+) winding anticlockwise  
```csharp
public static OpenTK.Vector4[] CreateQuadTriStrip(float width, int bitmapwidth, int bitmapheight, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null, float scale=1f, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_width'></a>
`width` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Width required
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_bitmapwidth'></a>
`bitmapwidth` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width of bitmap
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_bitmapheight'></a>
`bitmapheight` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height of bitmap
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Any rotation
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
World position
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Any sizing for both axis
  
<a name='GLOFC_GL4_ShapeFactory_GLShapeObjectFactory_CreateQuadTriStrip(float_int_int_System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3__float_bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Counter clock wise winding
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Quad
  
