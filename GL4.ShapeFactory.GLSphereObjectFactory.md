##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](GLOFC-Class-List#GLOFC_GL4_ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLSphereObjectFactory Class
Shape factory for spheres  
```csharp
public static class GLSphereObjectFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLSphereObjectFactory  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)'></a>
***
### GLSphereObjectFactory.CreateSphereFromTriangles(int, float, Nullable&lt;Vector3&gt;, bool) Method
Sphere in triangles  
```csharp
public static OpenTK.Vector4[] CreateSphereFromTriangles(int recursionlevel, float size, System.Nullable<OpenTK.Vector3> pos=null, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_recursionlevel'></a>
`recursionlevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Detail level, 3 provides a good sphere
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_size'></a>
`size` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of sphere
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional world position
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Winding of triangles
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vertex with W=1
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateTexturedSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)'></a>
***
### GLSphereObjectFactory.CreateTexturedSphereFromTriangles(int, float, Nullable&lt;Vector3&gt;, bool) Method
Sphere in triangles  
```csharp
public static System.Tuple<OpenTK.Vector4[],OpenTK.Vector2[]> CreateTexturedSphereFromTriangles(int recursionlevel, float size, System.Nullable<OpenTK.Vector3> pos=null, bool ccw=true);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateTexturedSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_recursionlevel'></a>
`recursionlevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Detail level, 3 provides a good sphere
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateTexturedSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_size'></a>
`size` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of sphere
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateTexturedSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional world position
  
<a name='GLOFC_GL4_ShapeFactory_GLSphereObjectFactory_CreateTexturedSphereFromTriangles(int_float_System_Nullable_OpenTK_Vector3__bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Winding of triangles
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
Tuple of Vertex with W=1 and texcoords
  
