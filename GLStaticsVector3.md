##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLStaticsVector3 Class
Static helper functions for Vector3  
```csharp
public static class GLStaticsVector3
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLStaticsVector3  
***
# Methods
<a name='GLOFC_GLStaticsVector3_Abs(OpenTK_Vector3)'></a>
***
### GLStaticsVector3.Abs(Vector3) Method
Absolute the components
```csharp
public static OpenTK.Vector3 Abs(this OpenTK.Vector3 v);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_Abs(OpenTK_Vector3)_v'></a>
`v` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3_OpenTK_Vector3_bool)'></a>
***
### GLStaticsVector3.AzEl(Vector3, Vector3, bool) Method
AZel between curpos and target 
```csharp
public static OpenTK.Vector2 AzEl(this OpenTK.Vector3 curpos, OpenTK.Vector3 target, bool returndegrees);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3_OpenTK_Vector3_bool)_curpos'></a>
`curpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3_OpenTK_Vector3_bool)_target'></a>
`target` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3_OpenTK_Vector3_bool)_returndegrees'></a>
`returndegrees` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3d_OpenTK_Vector3d_bool)'></a>
***
### GLStaticsVector3.AzEl(Vector3d, Vector3d, bool) Method
AZel between curpos and target 
```csharp
public static OpenTK.Vector2d AzEl(this OpenTK.Vector3d curpos, OpenTK.Vector3d target, bool returndegrees);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3d_OpenTK_Vector3d_bool)_curpos'></a>
`curpos` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3d_OpenTK_Vector3d_bool)_target'></a>
`target` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_AzEl(OpenTK_Vector3d_OpenTK_Vector3d_bool)_returndegrees'></a>
`returndegrees` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
##### Returns
[OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3_OpenTK_Vector2_float)'></a>
***
### GLStaticsVector3.CalculateEyePositionFromLookat(Vector3, Vector2, float) Method
From current lookat, calculate eyeposition, given a camera angle and a distance
```csharp
public static OpenTK.Vector3 CalculateEyePositionFromLookat(this OpenTK.Vector3 lookat, OpenTK.Vector2 cameradirdegreesp, float distance);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3_OpenTK_Vector2_float)_lookat'></a>
`lookat` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3_OpenTK_Vector2_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3_OpenTK_Vector2_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3d_OpenTK_Vector2d_double)'></a>
***
### GLStaticsVector3.CalculateEyePositionFromLookat(Vector3d, Vector2d, double) Method
From current lookat, calculate eyeposition, given a camera angle and a distance
```csharp
public static OpenTK.Vector3d CalculateEyePositionFromLookat(this OpenTK.Vector3d lookat, OpenTK.Vector2d cameradirdegreesp, double distance);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3d_OpenTK_Vector2d_double)_lookat'></a>
`lookat` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3d_OpenTK_Vector2d_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateEyePositionFromLookat(OpenTK_Vector3d_OpenTK_Vector2d_double)_distance'></a>
`distance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
##### Returns
[OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3_OpenTK_Vector2_float)'></a>
***
### GLStaticsVector3.CalculateLookatPositionFromEye(Vector3, Vector2, float) Method
Calculate look position from eye given distance 
```csharp
public static OpenTK.Vector3 CalculateLookatPositionFromEye(this OpenTK.Vector3 eyeposition, OpenTK.Vector2 cameradirdegreesp, float distance);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3_OpenTK_Vector2_float)_eyeposition'></a>
`eyeposition` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3_OpenTK_Vector2_float)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3_OpenTK_Vector2_float)_distance'></a>
`distance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3d_OpenTK_Vector2d_double)'></a>
***
### GLStaticsVector3.CalculateLookatPositionFromEye(Vector3d, Vector2d, double) Method
Calculate look position from eye given distance 
```csharp
public static OpenTK.Vector3d CalculateLookatPositionFromEye(this OpenTK.Vector3d eyeposition, OpenTK.Vector2d cameradirdegreesp, double distance);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3d_OpenTK_Vector2d_double)_eyeposition'></a>
`eyeposition` [OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3d_OpenTK_Vector2d_double)_cameradirdegreesp'></a>
`cameradirdegreesp` [OpenTK.Vector2d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2d 'OpenTK.Vector2d')  
  
<a name='GLOFC_GLStaticsVector3_CalculateLookatPositionFromEye(OpenTK_Vector3d_OpenTK_Vector2d_double)_distance'></a>
`distance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
##### Returns
[OpenTK.Vector3d](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3d 'OpenTK.Vector3d')  
  
<a name='GLOFC_GLStaticsVector3_Floor(OpenTK_Vector3)'></a>
***
### GLStaticsVector3.Floor(Vector3) Method
Floor the components
```csharp
public static OpenTK.Vector3 Floor(this OpenTK.Vector3 v);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_Floor(OpenTK_Vector3)_v'></a>
`v` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_FloorFract(OpenTK_Vector3_OpenTK_Vector3)'></a>
***
### GLStaticsVector3.FloorFract(Vector3, Vector3) Method
Floor and Fract the components 
```csharp
public static OpenTK.Vector3 FloorFract(this OpenTK.Vector3 v, out OpenTK.Vector3 fract);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_FloorFract(OpenTK_Vector3_OpenTK_Vector3)_v'></a>
`v` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_FloorFract(OpenTK_Vector3_OpenTK_Vector3)_fract'></a>
`fract` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_Fract(OpenTK_Vector3)'></a>
***
### GLStaticsVector3.Fract(Vector3) Method
Fract the components 
```csharp
public static OpenTK.Vector3 Fract(this OpenTK.Vector3 v);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_Fract(OpenTK_Vector3)_v'></a>
`v` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_Mix(OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### GLStaticsVector3.Mix(Vector3, Vector3, float) Method
Find position between two vectors with a definable position
```csharp
public static OpenTK.Vector3 Mix(OpenTK.Vector3 a, OpenTK.Vector3 b, float mix);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_Mix(OpenTK_Vector3_OpenTK_Vector3_float)_a'></a>
`a` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_Mix(OpenTK_Vector3_OpenTK_Vector3_float)_b'></a>
`b` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_Mix(OpenTK_Vector3_OpenTK_Vector3_float)_mix'></a>
`mix` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_ToVector4(OpenTK_Vector3_float)'></a>
***
### GLStaticsVector3.ToVector4(Vector3, float) Method
Translate to vector 4 
```csharp
public static OpenTK.Vector4 ToVector4(this OpenTK.Vector3 v, float w=0f);
```
##### Parameters
<a name='GLOFC_GLStaticsVector3_ToVector4(OpenTK_Vector3_float)_v'></a>
`v` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
  
<a name='GLOFC_GLStaticsVector3_ToVector4(OpenTK_Vector3_float)_w'></a>
`w` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')  
  
