##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.WaveFront](GLOFC-Class-List#GLOFC_WaveFront 'GLOFC.WaveFront')
***
### GLWaveformObjReader Class
Read text for a definition of a waveform object  
```csharp
public class GLWaveformObjReader
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLWaveformObjReader  
***
# Methods
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJData(string_bool_bool)'></a>
***
### GLWaveformObjReader.ReadOBJData(string, bool, bool) Method
Read objects from a string.  
```csharp
public System.Collections.Generic.List<GLOFC.WaveFront.GLWaveformObject> ReadOBJData(string textdescription, bool correctzforopengl=true, bool thrownotimplemented=false);
```
##### Parameters
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJData(string_bool_bool)_textdescription'></a>
`textdescription` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Wavefront definition of objects
  
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJData(string_bool_bool)_correctzforopengl'></a>
`correctzforopengl` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Correct for opengl orientation in z axis (true means invert)
  
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJData(string_bool_bool)_thrownotimplemented'></a>
`thrownotimplemented` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Throw on finding a not implemented descriptor
  
##### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLWaveformObject](GLOFC_WaveFront_GLWaveformObject 'GLOFC.WaveFront.GLWaveformObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of objects, or null if fails
##### Exceptions
[System.NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotImplementedException 'System.NotImplementedException')  
Descriptor not implemented
  
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJFile(string)'></a>
***
### GLWaveformObjReader.ReadOBJFile(string) Method
Read objects from file and return list of objects. Null if not read  
```csharp
public System.Collections.Generic.List<GLOFC.WaveFront.GLWaveformObject> ReadOBJFile(string path);
```
##### Parameters
<a name='GLOFC_WaveFront_GLWaveformObjReader_ReadOBJFile(string)_path'></a>
`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Path to file
  
##### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLWaveformObject](GLOFC_WaveFront_GLWaveformObject 'GLOFC.WaveFront.GLWaveformObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of wavefront objects or null if fails
  
