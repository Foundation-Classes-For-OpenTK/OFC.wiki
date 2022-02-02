##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](GLOFC-Class-List#GLOFC_GL4_ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLCylinderObjectFactory Class
Shape factory for cylinders  
```csharp
public static class GLCylinderObjectFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLCylinderObjectFactory  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)'></a>
***
### GLCylinderObjectFactory.CreateCylinderFromTriangles(float, float, int, int, bool, Nullable&lt;Vector3&gt;, bool) Method
Create a cyliner from triangles with text co-ords  
```csharp
public static System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[]> CreateCylinderFromTriangles(float radius, float height, int radialSegments, int heightSegments, bool caps, System.Nullable<OpenTK.Vector3> pos=null, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_radius'></a>
`radius` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Radius of cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Height of cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_radialSegments'></a>
`radialSegments` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of segments around the circumference. More makes it more smooth
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_heightSegments'></a>
`heightSegments` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of segments along the cylinder. More makes it more smooth
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_caps'></a>
`caps` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Produce the caps to the cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional, offset position to place model
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTriangles(float_float_int_int_bool_System_Nullable_OpenTK_Vector3__bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Wind either CCW or CW
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
Tuple of Vector4 vertex, Vector2 tex-coords
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)'></a>
***
### GLCylinderObjectFactory.CreateCylinderFromTrianglesIndexes(float, float, uint, uint, bool, Nullable&lt;Vector3&gt;, bool) Method
Create a cyliner from triangles with text co-ords, using an element index to reduce vertex count  
```csharp
public static System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[],uint[]> CreateCylinderFromTrianglesIndexes(float radius, float height, uint radialSegments, uint heightSegments, bool caps, System.Nullable<OpenTK.Vector3> pos=null, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_radius'></a>
`radius` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Radius of cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Height of cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_radialSegments'></a>
`radialSegments` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Number of segments around the circumference. More makes it more smooth
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_heightSegments'></a>
`heightSegments` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Number of segments along the cylinder. More makes it more smooth
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_caps'></a>
`caps` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Produce the caps to the cylinder
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional, offset position to place model
  
<a name='GLOFC_GL4_ShapeFactory_GLCylinderObjectFactory_CreateCylinderFromTrianglesIndexes(float_float_uint_uint_bool_System_Nullable_OpenTK_Vector3__bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Wind either CCW or CW
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-3 'System.Tuple`3')  
Tuple of Vector4 vertex, Vector2 tex-coords, element index array
  
