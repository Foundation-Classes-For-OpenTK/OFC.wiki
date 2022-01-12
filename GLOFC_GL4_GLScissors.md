#### [GLOFC](index 'index')
### [GLOFC.GL4](index#GLOFC_GL4 'GLOFC.GL4')
## GLScissors Class
Scissor control - use manually between render lists or use via operations  
```csharp
public static class GLScissors
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLScissors  
### Methods
<a name='GLOFC_GL4_GLScissors_Disable(int)'></a>
## GLScissors.Disable(int) Method
Disable scissor test on this viewport
```csharp
public static void Disable(int viewport);
```
#### Parameters
<a name='GLOFC_GL4_GLScissors_Disable(int)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)'></a>
## GLScissors.Set(int, Rectangle) Method
Enable scissor test on this viewport with this rectangle (0,0) is lower left
```csharp
public static void Set(int viewport, System.Drawing.Rectangle r);
```
#### Parameters
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle)_r'></a>
`r` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)'></a>
## GLScissors.Set(int, Rectangle, GLMatrixCalc) Method
Enable scissor test on this viewport with this rectangle (0,0) is top left, GLMatrixCalc gives screen size
```csharp
public static void Set(int viewport, System.Drawing.Rectangle r, GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_r'></a>
`r` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_GLScissors_Set(int_System_Drawing_Rectangle_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)'></a>
## GLScissors.SetToScreenCoords(int, GLMatrixCalc) Method
Calculate the area to scissor for the MatrixCalc screen coords..   
           Note scissor is defined by the openGL whole window, not its viewport.  
           
```csharp
public static void SetToScreenCoords(int viewport, GLOFC.GLMatrixCalc c);
```
#### Parameters
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)_viewport'></a>
`viewport` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_GLScissors_SetToScreenCoords(int_GLOFC_GLMatrixCalc)_c'></a>
`c` [GLMatrixCalc](GLOFC_GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
  
