##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLScissors Class
Scissor control - use manually between render lists or use via operations  
```csharp
public static class GLScissors
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLScissors  
***
# Methods
<a name='GLOFC_GL4_GLScissors_Disable(int)'></a>
***
### GLScissors.Disable(int) Method
Disable scissor test on this viewport
```csharp
public static void Disable(int viewport);
```
##### Parameters
<a name='GLOFC_GL4_GLScissors_Disable(int)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)'></a>
***
### GLScissors.Set(int, Rectangle) Method
Setup scissors using open GL co-ords  
```csharp
public static void Set(int viewport, System.Drawing.Rectangle rectangle);
```
##### Parameters
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)_rectangle'></a>
`rectangle` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
Rectangle in GL co-ords, 0,0 is lower left
  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)'></a>
***
### GLScissors.Set(int, Rectangle, GLMatrixCalc) Method
Setup scissors using MatrixCalc screen co-ords.  
```csharp
public static void Set(int viewport, System.Drawing.Rectangle rectangle, GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_rectangle'></a>
`rectangle` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
Rectangle in screen co-ords, 0,0 is top left
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
MatrixCalc with current screen setup
  
  
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)'></a>
***
### GLScissors.SetToScreenCoords(int, GLMatrixCalc) Method
Setup scissors to screen defined by MatrixCalc  
```csharp
public static void SetToScreenCoords(int viewport, GLOFC.GLMatrixCalc matrixcalc);
```
##### Parameters
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Viewport to scissor
  
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)_matrixcalc'></a>
`matrixcalc` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
MatrixCalc with current screen setup
  
  
