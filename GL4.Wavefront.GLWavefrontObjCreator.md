##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Wavefront](GLOFC-Class-List#GLOFC_GL4_Wavefront 'GLOFC.GL4.Wavefront')
***
### GLWavefrontObjCreator Class
This class takes a list of waveform objects, and creates shaders/renderable items to represent them, adding them  
to the GLItemsList and GLRenderProgramSortedList.  
```csharp
public class GLWavefrontObjCreator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLWavefrontObjCreator  
***
# Constructors
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_GLWavefrontObjCreator(GLOFC_GL4_GLItemsList_GLOFC_GL4_GLRenderProgramSortedList)'></a>
***
### GLWavefrontObjCreator.GLWavefrontObjCreator(GLItemsList, GLRenderProgramSortedList) Constructor
Constructor  
```csharp
public GLWavefrontObjCreator(GLOFC.GL4.GLItemsList itemlist, GLOFC.GL4.GLRenderProgramSortedList renderlist);
```
##### Parameters
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_GLWavefrontObjCreator(GLOFC_GL4_GLItemsList_GLOFC_GL4_GLRenderProgramSortedList)_itemlist'></a>
`itemlist` [GLItemsList](GL4.GLItemsList 'GLOFC.GL4.GLItemsList')  
Item list to store object onto
  
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_GLWavefrontObjCreator(GLOFC_GL4_GLItemsList_GLOFC_GL4_GLRenderProgramSortedList)_renderlist'></a>
`renderlist` [GLRenderProgramSortedList](GL4.GLRenderProgramSortedList 'GLOFC.GL4.GLRenderProgramSortedList')  
Render list to add renders to
  
  
***
# Properties
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_DefaultColor'></a>
***
### GLWavefrontObjCreator.DefaultColor Property
Default colour to use 
```csharp
public System.Drawing.Color DefaultColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
***
# Methods
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_Create(System_Collections_Generic_List_GLOFC_WaveFront_GLWaveformObject__OpenTK_Vector3_OpenTK_Vector3_float)'></a>
***
### GLWavefrontObjCreator.Create(List&lt;GLWaveformObject&gt;, Vector3, Vector3, float) Method
Create from waveform objects items to paint  
May use multiple creates on the same GLWaveFormObject object  
Ignore objects without materials or vertexes  
```csharp
public bool Create(System.Collections.Generic.List<GLOFC.WaveFront.GLWaveformObject> objects, OpenTK.Vector3 worldpos, OpenTK.Vector3 rotationradians, float scale=1f);
```
##### Parameters
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_Create(System_Collections_Generic_List_GLOFC_WaveFront_GLWaveformObject__OpenTK_Vector3_OpenTK_Vector3_float)_objects'></a>
`objects` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[GLWaveformObject](GLOFC_WaveFront_GLWaveformObject 'GLOFC.WaveFront.GLWaveformObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
List of waveform objects
  
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_Create(System_Collections_Generic_List_GLOFC_WaveFront_GLWaveformObject__OpenTK_Vector3_OpenTK_Vector3_float)_worldpos'></a>
`worldpos` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
World position to offset objects to 
  
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_Create(System_Collections_Generic_List_GLOFC_WaveFront_GLWaveformObject__OpenTK_Vector3_OpenTK_Vector3_float)_rotationradians'></a>
`rotationradians` [OpenTK.Vector3](https://docs.microsoft.com/en-us/dotnet/api/OpenTK.Vector3 'OpenTK.Vector3')  
Rotation to apply 
  
<a name='GLOFC_GL4_Wavefront_GLWavefrontObjCreator_Create(System_Collections_Generic_List_GLOFC_WaveFront_GLWaveformObject__OpenTK_Vector3_OpenTK_Vector3_float)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Scaling of objects
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if successfully created, else false if a material is not found
  
