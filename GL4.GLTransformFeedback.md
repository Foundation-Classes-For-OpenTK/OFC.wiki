##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLTransformFeedback Class
Holds a transform feedback object and has statics for general TF operations  
```csharp
public class GLTransformFeedback :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLTransformFeedback  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_GL4_GLTransformFeedback_GLTransformFeedback()'></a>
***
### GLTransformFeedback.GLTransformFeedback() Constructor
Construct a Transform Feedback object 
```csharp
public GLTransformFeedback();
```
  
***
# Properties
<a name='GLOFC_GL4_GLTransformFeedback_Id'></a>
***
### GLTransformFeedback.Id Property
GL ID 
```csharp
public int Id { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_GLTransformFeedback_Begin(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType)'></a>
***
### GLTransformFeedback.Begin(TransformFeedbackPrimitiveType) Method
Start feedback on the primitive type 
```csharp
public static void Begin(OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType t);
```
##### Parameters
<a name='GLOFC_GL4_GLTransformFeedback_Begin(OpenTK_Graphics_OpenGL4_TransformFeedbackPrimitiveType)_t'></a>
`t` [OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBeginTransformFeedback.xhtml 'OpenTK.Graphics.OpenGL4.TransformFeedbackPrimitiveType')  
  
  
<a name='GLOFC_GL4_GLTransformFeedback_Bind()'></a>
***
### GLTransformFeedback.Bind() Method
Bind this object to the transform feeback binding point  
           Note you will also need to make a buffer, and bind it using GLBuffer.BindTransformFeedback so there is a buffer ready to receive the feedback  
           
```csharp
public void Bind();
```
  
<a name='GLOFC_GL4_GLTransformFeedback_Dispose()'></a>
***
### GLTransformFeedback.Dispose() Method
Dispose of the object 
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_GL4_GLTransformFeedback_End()'></a>
***
### GLTransformFeedback.End() Method
End feedback 
```csharp
public static void End();
```
  
<a name='GLOFC_GL4_GLTransformFeedback_Pause()'></a>
***
### GLTransformFeedback.Pause() Method
Pause feedback 
```csharp
public static void Pause();
```
  
<a name='GLOFC_GL4_GLTransformFeedback_Resume()'></a>
***
### GLTransformFeedback.Resume() Method
Resume from pause 
```csharp
public static void Resume();
```
  
<a name='GLOFC_GL4_GLTransformFeedback_UnBind()'></a>
***
### GLTransformFeedback.UnBind() Method
Unbind this object 
```csharp
public static void UnBind();
```
  
