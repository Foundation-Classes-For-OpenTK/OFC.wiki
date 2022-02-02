##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLStaticsMatrix4 Class
Matrix 4 helpers  
```csharp
public static class GLStaticsMatrix4
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLStaticsMatrix4  
***
# Methods
<a name='GLOFC_GLStaticsMatrix4_ApproxEquals(OpenTK_Matrix4_OpenTK_Matrix4_float)'></a>
***
### GLStaticsMatrix4.ApproxEquals(Matrix4, Matrix4, float) Method
Perform Approx equals on two matrix, with definable maxerror  
```csharp
public static bool ApproxEquals(OpenTK.Matrix4 lm, OpenTK.Matrix4 rm, float maxerr=0.0001f);
```
##### Parameters
<a name='GLOFC_GLStaticsMatrix4_ApproxEquals(OpenTK_Matrix4_OpenTK_Matrix4_float)_lm'></a>
`lm` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GLStaticsMatrix4_ApproxEquals(OpenTK_Matrix4_OpenTK_Matrix4_float)_rm'></a>
`rm` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GLStaticsMatrix4_ApproxEquals(OpenTK_Matrix4_OpenTK_Matrix4_float)_maxerr'></a>
`maxerr` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrix(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3)'></a>
***
### GLStaticsMatrix4.CreateMatrix(Vector3, Vector3, Vector3) Method
Create a matrix from worldpos, size and rotation  
```csharp
public static OpenTK.Matrix4 CreateMatrix(OpenTK.Vector3 worldpos, OpenTK.Vector3 size, OpenTK.Vector3 rotationradians);
```
##### Parameters
<a name='GLOFC_GLStaticsMatrix4_CreateMatrix(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3)_worldpos'></a>
`worldpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrix(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3)_size'></a>
`size` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrix(OpenTK_Vector3_OpenTK_Vector3_OpenTK_Vector3)_rotationradians'></a>
`rotationradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrixPlanetRot(OpenTK_Vector3_OpenTK_Vector3_float_float)'></a>
***
### GLStaticsMatrix4.CreateMatrixPlanetRot(Vector3, Vector3, float, float) Method
Create a Planet type rotation matrix  
presumes axis is on X plane, positive tips away, and rotation on Y plane, postive values rotate anticlockwise  
```csharp
public static OpenTK.Matrix4 CreateMatrixPlanetRot(OpenTK.Vector3 worldpos, OpenTK.Vector3 size, float axis, float rotation);
```
##### Parameters
<a name='GLOFC_GLStaticsMatrix4_CreateMatrixPlanetRot(OpenTK_Vector3_OpenTK_Vector3_float_float)_worldpos'></a>
`worldpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrixPlanetRot(OpenTK_Vector3_OpenTK_Vector3_float_float)_size'></a>
`size` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrixPlanetRot(OpenTK_Vector3_OpenTK_Vector3_float_float)_axis'></a>
`axis` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_GLStaticsMatrix4_CreateMatrixPlanetRot(OpenTK_Vector3_OpenTK_Vector3_float_float)_rotation'></a>
`rotation` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
<a name='GLOFC_GLStaticsMatrix4_ToFloatArray(OpenTK_Matrix4)'></a>
***
### GLStaticsMatrix4.ToFloatArray(Matrix4) Method
To Float array  
opengl matrixes are layed out as  
 x.x x.y x.z 0       in row order in memory (locations 0,1,2,3 across)  
 y.x y.y y.z 0       x, y, z are 3-component vectors describing the matrix coordinate system(local coordinate system within relative to the global coordinate system).  
 z.x z.y z.z 0  
 p.x p.y p.z 1       p is a 3-component vector describing the origin of matrix coordinate system.  
 or in memory order: x.x x.y x.z 0 y.x y.y y.z 0 z.x z.y z.z 0 p.x p.y p.z 1  
```csharp
public static float[] ToFloatArray(this OpenTK.Matrix4 mat);
```
##### Parameters
<a name='GLOFC_GLStaticsMatrix4_ToFloatArray(OpenTK_Matrix4)_mat'></a>
`mat` [OpenTK.Matrix4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Matrix4 'OpenTK.Matrix4')  
  
##### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
