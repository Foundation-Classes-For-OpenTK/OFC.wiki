##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### IGLVertexArray Interface
Vertex Array Interface. To be attached to a renderableitem, vertex arrays need to be based on this 
```csharp
public interface IGLVertexArray :
System.IDisposable
```

Derived  
&#8627; [GLVertexArray](GL4.GLVertexArray 'GLOFC.GL4.GLVertexArray')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Properties
<a name='GLOFC_GL4_IGLVertexArray_Id'></a>
***
### IGLVertexArray.Id Property
```csharp
int Id { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_IGLVertexArray_Bind()'></a>
***
### IGLVertexArray.Bind() Method
called just before the item is drawn
```csharp
void Bind();
```
  
