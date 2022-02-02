##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLStaticsVector4 Class
Static helper functions for Vector4  
```csharp
public static class GLStaticsVector4
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLStaticsVector4  
***
# Methods
<a name='GLOFC_GLStaticsVector4_Average(OpenTK_Vector4__)'></a>
***
### GLStaticsVector4.Average(Vector4[]) Method
Average points in array 
```csharp
public static OpenTK.Vector4 Average(this OpenTK.Vector4[] array);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_Average(OpenTK_Vector4__)_array'></a>
`array` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_float_float)'></a>
***
### GLStaticsVector4.FindVectorFromZ(Vector4, Vector4, float, float) Method
Given a z position, and a vector from x0 to x1, is there a point on that vector which has the same z?  otherwise return NAN
```csharp
public static OpenTK.Vector4 FindVectorFromZ(this OpenTK.Vector4 x0, OpenTK.Vector4 x1, float z, float w=1f);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_float_float)_x0'></a>
`x0` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_float_float)_x1'></a>
`x1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_float_float)_z'></a>
`z` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_float_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)'></a>
***
### GLStaticsVector4.FindVectorFromZ(Vector4, Vector4, Vector4[], int, float, float) Method
Given two vectors, and a intercept in z, return vectors 
```csharp
public static float FindVectorFromZ(this OpenTK.Vector4 x0, OpenTK.Vector4 x1, ref OpenTK.Vector4[] vec, ref int count, float z, float w=1f);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_x0'></a>
`x0` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_x1'></a>
`x1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_vec'></a>
`vec` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_z'></a>
`z` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___int_float_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)'></a>
***
### GLStaticsVector4.FindVectorFromZ(Vector4, Vector4, Vector4[], Vector3[], Vector3, int, float, float) Method
Given two vectors, and a intercept in z, return vectors and tex co-ords 
```csharp
public static float FindVectorFromZ(this OpenTK.Vector4 x0, OpenTK.Vector4 x1, ref OpenTK.Vector4[] vec, ref OpenTK.Vector3[] tex, OpenTK.Vector3 template, ref int count, float z, float w=1f);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_x0'></a>
`x0` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_x1'></a>
`x1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_vec'></a>
`vec` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_tex'></a>
`tex` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_template'></a>
`template` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_z'></a>
`z` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_FindVectorFromZ(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4___OpenTK_Vector3___OpenTK_Vector3_int_float_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_InterceptPercent(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)'></a>
***
### GLStaticsVector4.InterceptPercent(Vector4, Vector4, Vector4) Method
Give the % (less than 0 before, 0..1 inside, greater than 1 after) of a point on vector from this->x1, the point being perpendicular to x2.
```csharp
public static float InterceptPercent(this OpenTK.Vector4 x0, OpenTK.Vector4 x1, OpenTK.Vector4 x2);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_InterceptPercent(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_x0'></a>
`x0` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_InterceptPercent(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_x1'></a>
`x1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_InterceptPercent(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_x2'></a>
`x2` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_MinMaxZ(OpenTK_Vector4___int_int)'></a>
***
### GLStaticsVector4.MinMaxZ(Vector4[], int, int) Method
Minimum and maximise find on Z 
```csharp
public static void MinMaxZ(this OpenTK.Vector4[] vertices, out int minzindex, out int maxzindex);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_MinMaxZ(OpenTK_Vector4___int_int)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_MinMaxZ(OpenTK_Vector4___int_int)_minzindex'></a>
`minzindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GLStaticsVector4_MinMaxZ(OpenTK_Vector4___int_int)_maxzindex'></a>
`maxzindex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GLStaticsVector4_PMSquare(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)'></a>
***
### GLStaticsVector4.PMSquare(Vector4, Vector4, Vector4) Method
Dot product 
```csharp
public static float PMSquare(OpenTK.Vector4 p1, OpenTK.Vector4 p2, OpenTK.Vector4 p3);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_PMSquare(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_p1'></a>
`p1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_PMSquare(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_p2'></a>
`p2` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_PMSquare(OpenTK_Vector4_OpenTK_Vector4_OpenTK_Vector4)_p3'></a>
`p3` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsVector4_PointAlongPath(OpenTK_Vector4_OpenTK_Vector4_float)'></a>
***
### GLStaticsVector4.PointAlongPath(Vector4, Vector4, float) Method
Given an intercept point, return vector between two points 
```csharp
public static OpenTK.Vector4 PointAlongPath(this OpenTK.Vector4 x0, OpenTK.Vector4 x1, float i);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_PointAlongPath(OpenTK_Vector4_OpenTK_Vector4_float)_x0'></a>
`x0` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_PointAlongPath(OpenTK_Vector4_OpenTK_Vector4_float)_x1'></a>
`x1` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_PointAlongPath(OpenTK_Vector4_OpenTK_Vector4_float)_i'></a>
`i` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_RotPos(OpenTK_Vector4___System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3_)'></a>
***
### GLStaticsVector4.RotPos(Vector4[], Nullable&lt;Vector3&gt;, Nullable&lt;Vector3&gt;) Method
Rotate and translate an array of vertices 
```csharp
public static void RotPos(ref OpenTK.Vector4[] vertices, System.Nullable<OpenTK.Vector3> rotationradians=null, System.Nullable<OpenTK.Vector3> pos=null);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_RotPos(OpenTK_Vector4___System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3_)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_RotPos(OpenTK_Vector4___System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3_)_rotationradians'></a>
`rotationradians` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
<a name='GLOFC_GLStaticsVector4_RotPos(OpenTK_Vector4___System_Nullable_OpenTK_Vector3__System_Nullable_OpenTK_Vector3_)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
  
<a name='GLOFC_GLStaticsVector4_ToDefinition(OpenTK_Vector4___string)'></a>
***
### GLStaticsVector4.ToDefinition(Vector4[], string) Method
Output arra of vectors as a string 
```csharp
public static string ToDefinition(this OpenTK.Vector4[] va, string def="vec4");
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_ToDefinition(OpenTK_Vector4___string)_va'></a>
`va` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_ToDefinition(OpenTK_Vector4___string)_def'></a>
`def` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GLStaticsVector4_ToStringVec(OpenTK_Vector4_string)'></a>
***
### GLStaticsVector4.ToStringVec(Vector4, string) Method
ToString 
```csharp
public static string ToStringVec(this OpenTK.Vector4 vertices, string wformat=null);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_ToStringVec(OpenTK_Vector4_string)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_ToStringVec(OpenTK_Vector4_string)_wformat'></a>
`wformat` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GLStaticsVector4_ToVector3(OpenTK_Vector4)'></a>
***
### GLStaticsVector4.ToVector3(Vector4) Method
Convert to vector 3 
```csharp
public static OpenTK.Vector3 ToVector3(this OpenTK.Vector4 v);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_ToVector3(OpenTK_Vector4)_v'></a>
`v` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector4_ToVector4(System_Drawing_Color)'></a>
***
### GLStaticsVector4.ToVector4(Color) Method
Color to vector4 
```csharp
public static OpenTK.Vector4 ToVector4(this System.Drawing.Color color);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_ToVector4(System_Drawing_Color)_color'></a>
`color` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_ToVector4(System_Drawing_Color___float)'></a>
***
### GLStaticsVector4.ToVector4(Color[], float) Method
Color array to Vector4 array 
```csharp
public static OpenTK.Vector4[] ToVector4(this System.Drawing.Color[] array, float alphaoverride=-1f);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_ToVector4(System_Drawing_Color___float)_array'></a>
`array` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_ToVector4(System_Drawing_Color___float)_alphaoverride'></a>
`alphaoverride` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)'></a>
***
### GLStaticsVector4.Transform(Vector4[], Matrix4) Method
Transform array of vectors
```csharp
public static void Transform(ref OpenTK.Vector4[] vertices, OpenTK.Matrix4 trans);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)_trans'></a>
`trans` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
  
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)'></a>
***
### GLStaticsVector4.Transform(Vector4[], Matrix4) Method
Transform array of vectors
```csharp
public static OpenTK.Vector4[] Transform(this OpenTK.Vector4[] vertices, OpenTK.Matrix4 trans);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_Transform(OpenTK_Vector4___OpenTK_Matrix4)_trans'></a>
`trans` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4_OpenTK_Vector3)'></a>
***
### GLStaticsVector4.Translate(Vector4, Vector3) Method
Translate vector 
```csharp
public static OpenTK.Vector4 Translate(this OpenTK.Vector4 Vertex, OpenTK.Vector3 offset);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4_OpenTK_Vector3)_Vertex'></a>
`Vertex` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4_OpenTK_Vector3)_offset'></a>
`offset` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4___OpenTK_Vector3)'></a>
***
### GLStaticsVector4.Translate(Vector4[], Vector3) Method
Translate array of vectors 
```csharp
public static void Translate(ref OpenTK.Vector4[] vertices, OpenTK.Vector3 pos);
```
##### Parameters
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4___OpenTK_Vector3)_vertices'></a>
`vertices` [OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_GLStaticsVector4_Translate(OpenTK_Vector4___OpenTK_Vector3)_pos'></a>
`pos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
  
