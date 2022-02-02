##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](GLOFC-Class-List#GLOFC_GL4_ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLTapeNormalObjectFactory Class
Shape factor for tapes  
```csharp
public static class GLTapeNormalObjectFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLTapeNormalObjectFactory  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)'></a>
***
### GLTapeNormalObjectFactory.CreateTape(Vector3, Vector3, float, float, float) Method
Create a tape segment returning vertex points and normals  
A tape, between start and end, of width. Minimum of 4 vertex is created.  
You can select rotation around y in radians  
Segment length is the length between each set of vector points  
Margin is offset to start from and end from from points  
```csharp
public static System.Tuple<OpenTK.Vector4[],OpenTK.Vector4[]> CreateTape(OpenTK.Vector3 start, OpenTK.Vector3 end, float segmentlength=1f, float rotationaroundyradians=0f, float margin=0f);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)_start'></a>
`start` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Start point
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)_end'></a>
`end` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
End point
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)_segmentlength'></a>
`segmentlength` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Segment length, for each triangle pair making up the tape
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)_rotationaroundyradians'></a>
`rotationaroundyradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Rotate the tape around its axis
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector3_OpenTK_Vector3_float_float_float)_margin'></a>
`margin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Space between each segment
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
Tuple of Return list of points, Normals to each point
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)'></a>
***
### GLTapeNormalObjectFactory.CreateTape(Vector4[], Color[], float, float, float, uint, int) Method
Create a tape returning vectors and normals with element indexes. Use with a TriangleStrip  
The tape is segmented, and roty determines if its flat to Y or not  
The series of tapes with a margin between them.    
This provides the element index buffer indices as well  
Aligns the element indexes start point for each tape to modulo N to allow trianglestrip to work properly (4 normally)  
You pass in colour array, or null, to add colour information to tape W values.  Note colour is one less in length than points array  
```csharp
public static System.Tuple<System.Collections.Generic.List<OpenTK.Vector4>,System.Collections.Generic.List<OpenTK.Vector4>,System.Collections.Generic.List<uint>,OpenTK.Graphics.OpenGL4.DrawElementsType> CreateTape(OpenTK.Vector4[] points, System.Drawing.Color[] colours, float segmentlength=1f, float rotationaroundyradians=0f, float margin=0f, uint restartindex=uint.MaxValue, int modulo=4);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_points'></a>
`points` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Points along which the tape should go. Minimum 2 points
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_colours'></a>
`colours` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array of colours to use, per segment. Color is packed into W of Vector4 positions on every vertex of a segment
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_segmentlength'></a>
`segmentlength` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Segment length, for each triangle pair making up the tape
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_rotationaroundyradians'></a>
`rotationaroundyradians` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Rotate the tape around its axis
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_margin'></a>
`margin` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Space between each segment
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_restartindex'></a>
`restartindex` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
The element restart index to use
  
<a name='GLOFC_GL4_ShapeFactory_GLTapeNormalObjectFactory_CreateTape(OpenTK_Vector4___System_Drawing_Color___float_float_float_uint_int)_modulo'></a>
`modulo` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The alignment of each segment start vertex index, to align for triangle strip use
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')[OpenTK.Graphics.OpenGL4.DrawElementsType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElementsIndirect.xhtml 'OpenTK.Graphics.OpenGL4.DrawElementsType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-4 'System.Tuple`4')  
Return list of points, List of normals, element buffer indexes, and the indexor draw element type
  
