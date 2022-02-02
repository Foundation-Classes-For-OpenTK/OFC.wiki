##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](GLOFC-Class-List#GLOFC_GL4_ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLCubeObjectFactory Class
Shape factory for cubes  
```csharp
public static class GLCubeObjectFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLCubeObjectFactory  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateCubeTexTriangles()'></a>
***
### GLCubeObjectFactory.CreateCubeTexTriangles() Method
Create Tex Triangles for a cube  
```csharp
public static OpenTK.Vector2[] CreateCubeTexTriangles();
```
##### Returns
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector2[] 
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides___System_Nullable_OpenTK_Vector3_)'></a>
***
### GLCubeObjectFactory.CreateSolidCubeFromTriangles(float, Sides[], Nullable&lt;Vector3&gt;) Method
A solid cube built with triangles
```csharp
public static OpenTK.Vector4[] CreateSolidCubeFromTriangles(float size, GLOFC.GL4.ShapeFactory.GLCubeObjectFactory.Sides[] sides, System.Nullable<OpenTK.Vector3> pos=null);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides___System_Nullable_OpenTK_Vector3_)_size'></a>
`size` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of sides
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides___System_Nullable_OpenTK_Vector3_)_sides'></a>
`sides` [Sides](GL4.ShapeFactory.GLCubeObjectFactory#GLOFC.GL4.ShapeFactory.GLCubeObjectFactory.Sides 'GLOFC.GL4.ShapeFactory.GLCubeObjectFactory.Sides')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
What sides to construct
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides___System_Nullable_OpenTK_Vector3_)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional, offset position to place model
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector4 array of positions (w=1)
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_System_Nullable_OpenTK_Vector3_)'></a>
***
### GLCubeObjectFactory.CreateSolidCubeFromTriangles(float, Nullable&lt;Vector3&gt;) Method
A solid cube built with triangles
```csharp
public static OpenTK.Vector4[] CreateSolidCubeFromTriangles(float size, System.Nullable<OpenTK.Vector3> pos=null);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_System_Nullable_OpenTK_Vector3_)_size'></a>
`size` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of sides
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateSolidCubeFromTriangles(float_System_Nullable_OpenTK_Vector3_)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional, offset position to place model
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector4 array of positions (w=1)
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateTexTriangles(int)'></a>
***
### GLCubeObjectFactory.CreateTexTriangles(int) Method
Create Tex Triangles for textures - 1/0 co-ordinates. Two triangles per side  
```csharp
public static OpenTK.Vector2[] CreateTexTriangles(int number);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateTexTriangles(int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of sides
  
##### Returns
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector2[] 
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateVertexPointCube(float_System_Nullable_OpenTK_Vector3_)'></a>
***
### GLCubeObjectFactory.CreateVertexPointCube(float, Nullable&lt;Vector3&gt;) Method
Create a point cube - a set of vertex on each point of a cube  
```csharp
public static OpenTK.Vector4[] CreateVertexPointCube(float size, System.Nullable<OpenTK.Vector3> pos=null);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateVertexPointCube(float_System_Nullable_OpenTK_Vector3_)_size'></a>
`size` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of cub
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_CreateVertexPointCube(float_System_Nullable_OpenTK_Vector3_)_pos'></a>
`pos` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional, offset position to place model
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
***
# Enums
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides'></a>
***
### GLCubeObjectFactory.Sides Enum
Cube Sides
```csharp
public enum GLCubeObjectFactory.Sides

```
##### Fields
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_All'></a>
`All` 6  
All
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Back'></a>
`Back` 3  
Back
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Bottom'></a>
`Bottom` 4  
Bottom
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Front'></a>
`Front` 2  
Front
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Left'></a>
`Left` 0  
Left
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Right'></a>
`Right` 1  
Right
  
<a name='GLOFC_GL4_ShapeFactory_GLCubeObjectFactory_Sides_Top'></a>
`Top` 5  
Top
  
  
