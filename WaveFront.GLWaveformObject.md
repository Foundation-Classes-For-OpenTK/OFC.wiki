##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.WaveFront](GLOFC-Class-List#GLOFC_WaveFront 'GLOFC.WaveFront')
***
### GLWaveformObject Class
Wavefront object, pointing to vertices (may be shared with other objects)    
Indicies, and containing meta data like materials  
```csharp
public class GLWaveformObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLWaveformObject  
***
# Constructors
<a name='GLOFC_WaveFront_GLWaveformObject_GLWaveformObject(GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_GLOFC_GLMeshVertices_string)'></a>
***
### GLWaveformObject.GLWaveformObject(ObjectTypeEnum, GLMeshVertices, string) Constructor
Construct a object  
```csharp
public GLWaveformObject(GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum objecttype, GLOFC.GLMeshVertices meshvertices, string material);
```
##### Parameters
<a name='GLOFC_WaveFront_GLWaveformObject_GLWaveformObject(GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_GLOFC_GLMeshVertices_string)_objecttype'></a>
`objecttype` [ObjectTypeEnum](WaveFront.GLWaveformObject#GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum 'GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum')  
Object type
  
<a name='GLOFC_WaveFront_GLWaveformObject_GLWaveformObject(GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_GLOFC_GLMeshVertices_string)_meshvertices'></a>
`meshvertices` [GLMeshVertices](GLMeshVertices 'GLOFC.GLMeshVertices')  
Mesh vertices
  
<a name='GLOFC_WaveFront_GLWaveformObject_GLWaveformObject(GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_GLOFC_GLMeshVertices_string)_material'></a>
`material` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Object material
  
  
***
# Properties
<a name='GLOFC_WaveFront_GLWaveformObject_GroupName'></a>
***
### GLWaveformObject.GroupName Property
Object groupname
```csharp
public string GroupName { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_WaveFront_GLWaveformObject_Indices'></a>
***
### GLWaveformObject.Indices Property
Object indices mesh of vertex, texture vertex and normals
```csharp
public GLOFC.GLMeshIndices Indices { get; set; }
```
##### Property Value
[GLMeshIndices](GLMeshIndices 'GLOFC.GLMeshIndices')
  
<a name='GLOFC_WaveFront_GLWaveformObject_Material'></a>
***
### GLWaveformObject.Material Property
Object material 
```csharp
public string Material { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_WaveFront_GLWaveformObject_MatLibname'></a>
***
### GLWaveformObject.MatLibname Property
Material library name
```csharp
public string MatLibname { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_WaveFront_GLWaveformObject_ObjectName'></a>
***
### GLWaveformObject.ObjectName Property
Object name
```csharp
public string ObjectName { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_WaveFront_GLWaveformObject_ObjectType'></a>
***
### GLWaveformObject.ObjectType Property
Object type
```csharp
public GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum ObjectType { get; set; }
```
##### Property Value
[ObjectTypeEnum](WaveFront.GLWaveformObject#GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum 'GLOFC.WaveFront.GLWaveformObject.ObjectTypeEnum')
  
<a name='GLOFC_WaveFront_GLWaveformObject_Vertices'></a>
***
### GLWaveformObject.Vertices Property
Object vertex mesh of vertex, texture vertex and normals 
```csharp
public GLOFC.GLMeshVertices Vertices { get; set; }
```
##### Property Value
[GLMeshVertices](GLMeshVertices 'GLOFC.GLMeshVertices')
  
***
# Enums
<a name='GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum'></a>
***
### GLWaveformObject.ObjectTypeEnum Enum
The object type 
```csharp
public enum GLWaveformObject.ObjectTypeEnum

```
##### Fields
<a name='GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_Polygon'></a>
`Polygon` 1  
Polygon type 
  
<a name='GLOFC_WaveFront_GLWaveformObject_ObjectTypeEnum_Unassigned'></a>
`Unassigned` 0  
Unassigned type
  
  
