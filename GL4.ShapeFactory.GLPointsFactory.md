##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.ShapeFactory](GLOFC-Class-List#GLOFC_GL4_ShapeFactory 'GLOFC.GL4.ShapeFactory')
***
### GLPointsFactory Class
Shape factory for Points  
```csharp
public static class GLPointsFactory
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLPointsFactory  
***
# Methods
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)'></a>
***
### GLPointsFactory.RandomStars(int, float, float, float, float, float, float, Random, int) Method
Random stars  
```csharp
public static OpenTK.Vector3[] RandomStars(int number, float left, float right, float front, float back, float top, float bottom, System.Random rnd=null, int seed=23);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Count
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_left'></a>
`left` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Left side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_right'></a>
`right` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Right side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_front'></a>
`front` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Front side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_back'></a>
`back` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Back side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_top'></a>
`top` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Top side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_bottom'></a>
`bottom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Bottom side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_rnd'></a>
`rnd` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
Random class to get values from, or null for autocreate
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars(int_float_float_float_float_float_float_System_Random_int)_seed'></a>
`seed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Seed for random class if rnd=null
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector3[]
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)'></a>
***
### GLPointsFactory.RandomStars4(GLBuffer, int, float, float, float, float, float, float, Random, int, float) Method
Random stars in a box, filling a buffer  
```csharp
public static void RandomStars4(GLOFC.GL4.GLBuffer buffer, int number, float left, float right, float front, float back, float top, float bottom, System.Random rnd=null, int seed=23, float w=1f);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_buffer'></a>
`buffer` [GLBuffer](GL4.GLBuffer 'GLOFC.GL4.GLBuffer')  
GL Buffer
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Count
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_left'></a>
`left` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Left side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_right'></a>
`right` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Right side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_front'></a>
`front` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Front side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_back'></a>
`back` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Back side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_top'></a>
`top` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Top side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_bottom'></a>
`bottom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Bottom side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_rnd'></a>
`rnd` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
Random class to get values from, or null for autocreate
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_seed'></a>
`seed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Seed for random class if rnd=null 
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(GLOFC_GL4_GLBuffer_int_float_float_float_float_float_float_System_Random_int_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Value for Vector4.w
  
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)'></a>
***
### GLPointsFactory.RandomStars4(int, float, float, float, float, float, float, Random, int, float) Method
Random stars in a box  
```csharp
public static OpenTK.Vector4[] RandomStars4(int number, float left, float right, float front, float back, float top, float bottom, System.Random rnd=null, int seed=23, float w=1f);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Count
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_left'></a>
`left` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Left side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_right'></a>
`right` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Right side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_front'></a>
`front` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Front side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_back'></a>
`back` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Back side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_top'></a>
`top` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Top side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_bottom'></a>
`bottom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Bottom side of box
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_rnd'></a>
`rnd` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
Random class to get values from, or null for autocreate
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_seed'></a>
`seed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Seed for random class if rnd=null
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_float_System_Random_int_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Value for Vector4.w
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector4[]
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)'></a>
***
### GLPointsFactory.RandomStars4(int, float, float, float, float, float, Random, int, float) Method
Random stars in a disc  
```csharp
public static OpenTK.Vector4[] RandomStars4(int number, float x, float z, float dist, float top, float bottom, System.Random rnd=null, int seed=23, float w=1f);
```
##### Parameters
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_number'></a>
`number` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Count
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_x'></a>
`x` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Centre of x
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_z'></a>
`z` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Centre of z
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_dist'></a>
`dist` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Size of disc
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_top'></a>
`top` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Top side of area
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_bottom'></a>
`bottom` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Bottom side of area
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_rnd'></a>
`rnd` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
Random class to get values from, or null for autocreate
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_seed'></a>
`seed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Seed for random class if rnd=null
  
<a name='GLOFC_GL4_ShapeFactory_GLPointsFactory_RandomStars4(int_float_float_float_float_float_System_Random_int_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Value for Vector4.w
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Vector4[]
  
