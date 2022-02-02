##### [GLOFC](index 'index')
#### [GLOFC.GL4](index#GLOFC_GL4 'GLOFC.GL4')
***
### GLTransformFeedbackObject Class
Holds a transform feedback object and has statics for general TF operations  
```csharp
public class GLTransformFeedbackObject :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLTransformFeedbackObject  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLTransformFeedbackObject_GLTransformFeedbackObject()'></a>
***
### GLTransformFeedbackObject.GLTransformFeedbackObject() Constructor
Construct a Transform Feedback object 
```csharp
public GLTransformFeedbackObject();
```
  
***
# Properties
<a name='GLOFC_GL4_GLTransformFeedbackObject_Id'></a>
***
### GLTransformFeedbackObject.Id Property
GL ID 
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLTransformFeedbackObject_Begin(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType)'></a>
***
### GLTransformFeedbackObject.Begin(TransformFeedbackPrimitiveType) Method
Start feedback on the primitive type 
```csharp
public static void Begin(OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType t);
```
##### Parameters
<a name='GLOFC_GL4_GLTransformFeedbackObject_Begin(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.google.com/search?q=opengl+TransformFeedbackPrimitiveType 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')  
  
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_Bind()'></a>
***
### GLTransformFeedbackObject.Bind() Method
Bind this object to the transform feeback binding point
```csharp
public void Bind();
```
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_Dispose()'></a>
***
### GLTransformFeedbackObject.Dispose() Method
Dispose of the object 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_End()'></a>
***
### GLTransformFeedbackObject.End() Method
End feedback 
```csharp
public static void End();
```
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_Pause()'></a>
***
### GLTransformFeedbackObject.Pause() Method
Pause feedback 
```csharp
public static void Pause();
```
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_Resume()'></a>
***
### GLTransformFeedbackObject.Resume() Method
Resume from pause 
```csharp
public static void Resume();
```
  
<a name='GLOFC_GL4_GLTransformFeedbackObject_UnBind()'></a>
***
### GLTransformFeedbackObject.UnBind() Method
Unbind this object 
```csharp
public static void UnBind();
```
  
