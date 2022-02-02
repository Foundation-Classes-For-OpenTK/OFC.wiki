##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLMeshVertices Class
Class holds a mesh consisting of vertices, texture vertices, Normals  
```csharp
public class GLMeshVertices
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMeshVertices  
***
# Constructors
<a name='GLOFC_GLMeshVertices_GLMeshVertices()'></a>
***
### GLMeshVertices.GLMeshVertices() Constructor
Default Constructor 
```csharp
public GLMeshVertices();
```
  
<a name='GLOFC_GLMeshVertices_GLMeshVertices(System_Collections_Generic_List_OpenTK_Vector4__System_Collections_Generic_List_OpenTK_Vector3__System_Collections_Generic_List_OpenTK_Vector3_)'></a>
***
### GLMeshVertices.GLMeshVertices(List&lt;Vector4&gt;, List&lt;Vector3&gt;, List&lt;Vector3&gt;) Constructor
Construct a vertices list from data  
```csharp
public GLMeshVertices(System.Collections.Generic.List<OpenTK.Vector4> verts, System.Collections.Generic.List<OpenTK.Vector3> texvert, System.Collections.Generic.List<OpenTK.Vector3> norms);
```
##### Parameters
<a name='GLOFC_GLMeshVertices_GLMeshVertices(System_Collections_Generic_List_OpenTK_Vector4__System_Collections_Generic_List_OpenTK_Vector3__System_Collections_Generic_List_OpenTK_Vector3_)_verts'></a>
`verts` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of vertices
  
<a name='GLOFC_GLMeshVertices_GLMeshVertices(System_Collections_Generic_List_OpenTK_Vector4__System_Collections_Generic_List_OpenTK_Vector3__System_Collections_Generic_List_OpenTK_Vector3_)_texvert'></a>
`texvert` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of textures Vertexes
  
<a name='GLOFC_GLMeshVertices_GLMeshVertices(System_Collections_Generic_List_OpenTK_Vector4__System_Collections_Generic_List_OpenTK_Vector3__System_Collections_Generic_List_OpenTK_Vector3_)_norms'></a>
`norms` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of normals
  
  
***
# Properties
<a name='GLOFC_GLMeshVertices_Normals'></a>
***
### GLMeshVertices.Normals Property
List of normals 
```csharp
public System.Collections.Generic.List<OpenTK.Vector3> Normals { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshVertices_TextureVertices'></a>
***
### GLMeshVertices.TextureVertices Property
List of texture vertices 
```csharp
public System.Collections.Generic.List<OpenTK.Vector3> TextureVertices { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshVertices_TextureVertices2'></a>
***
### GLMeshVertices.TextureVertices2 Property
List of texture vertices Vector2 
```csharp
public System.Collections.Generic.List<OpenTK.Vector2> TextureVertices2 { get; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshVertices_TextureVertices2Array'></a>
***
### GLMeshVertices.TextureVertices2Array Property
Array of texture vertices Vector2 
```csharp
public OpenTK.Vector2[] TextureVertices2Array { get; }
```
##### Property Value
[OpenTK.Vector2](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector2 'OpenTK.Vector2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='GLOFC_GLMeshVertices_Vertices'></a>
***
### GLMeshVertices.Vertices Property
List of vertices
```csharp
public System.Collections.Generic.List<OpenTK.Vector4> Vertices { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[OpenTK.Vector4](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector4 'OpenTK.Vector4')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
