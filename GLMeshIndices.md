##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC](GLOFC-Class-List#GLOFC 'GLOFC')
***
### GLMeshIndices Class
Class holds a list of Mesh Indices for Vertex, Textures and Normals  
```csharp
public class GLMeshIndices
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMeshIndices  
***
# Constructors
<a name='GLOFC_GLMeshIndices_GLMeshIndices()'></a>
***
### GLMeshIndices.GLMeshIndices() Constructor
Default Constructor 
```csharp
public GLMeshIndices();
```
  
<a name='GLOFC_GLMeshIndices_GLMeshIndices(System_Collections_Generic_List_uint__System_Collections_Generic_List_uint__System_Collections_Generic_List_uint_)'></a>
***
### GLMeshIndices.GLMeshIndices(List&lt;uint&gt;, List&lt;uint&gt;, List&lt;uint&gt;) Constructor
Construct from a list of indices for vertex, texture and normals  
```csharp
public GLMeshIndices(System.Collections.Generic.List<uint> vertindex, System.Collections.Generic.List<uint> texindex, System.Collections.Generic.List<uint> normindex);
```
##### Parameters
<a name='GLOFC_GLMeshIndices_GLMeshIndices(System_Collections_Generic_List_uint__System_Collections_Generic_List_uint__System_Collections_Generic_List_uint_)_vertindex'></a>
`vertindex` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
<a name='GLOFC_GLMeshIndices_GLMeshIndices(System_Collections_Generic_List_uint__System_Collections_Generic_List_uint__System_Collections_Generic_List_uint_)_texindex'></a>
`texindex` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
<a name='GLOFC_GLMeshIndices_GLMeshIndices(System_Collections_Generic_List_uint__System_Collections_Generic_List_uint__System_Collections_Generic_List_uint_)_normindex'></a>
`normindex` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
  
***
# Properties
<a name='GLOFC_GLMeshIndices_NormalIndices'></a>
***
### GLMeshIndices.NormalIndices Property
List of normal indices  
```csharp
public System.Collections.Generic.List<uint> NormalIndices { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshIndices_TextureIndices'></a>
***
### GLMeshIndices.TextureIndices Property
List of texture indices 
```csharp
public System.Collections.Generic.List<uint> TextureIndices { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshIndices_VertexIndices'></a>
***
### GLMeshIndices.VertexIndices Property
List of vertex indices 
```csharp
public System.Collections.Generic.List<uint> VertexIndices { get; set; }
```
##### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='GLOFC_GLMeshIndices_VertexIndicesArray'></a>
***
### GLMeshIndices.VertexIndicesArray Property
Vertex indices as an array 
```csharp
public uint[] VertexIndicesArray { get; }
```
##### Property Value
[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
***
# Methods
<a name='GLOFC_GLMeshIndices_RefactorVertexIndicesIntoTriangles(bool)'></a>
***
### GLMeshIndices.RefactorVertexIndicesIntoTriangles(bool) Method
Refactor the indices into triangles, wound either CCW or CW 
```csharp
public void RefactorVertexIndicesIntoTriangles(bool ccw=true);
```
##### Parameters
<a name='GLOFC_GLMeshIndices_RefactorVertexIndicesIntoTriangles(bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
