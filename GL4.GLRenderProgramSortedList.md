##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4](GLOFC-Class-List#GLOFC_GL4 'GLOFC.GL4')
***
### GLRenderProgramSortedList Class
This is a render list, holding a list of Shader programs  
Each shader program is associated with zero or more RenderableItems   
The shader calls Start() for each shader, then goes thru the render list (if it has one) , setting up the render control, then Binding and Rendering each item  
then it calls Finish() on the shader and moves onto the next one.  
Shaders are executed in the order added, and all renderable items below them are executed in order added to that shader (unless overriden by atend flag)  
You can decide to force the normal renderable items to be added to the end of the list (creating a duplicate shader at the end if required) instead of the first instance of the shader  
Compute shaders are always added onto the end the end of the shader list  
Operations added in a shader slot are always added onto the end the end of the shader list  
You can add an operation to the render list of a shader as well.  
```csharp
public class GLRenderProgramSortedList
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLRenderProgramSortedList  

Derived  
&#8627; [GLComputeShaderList](GL4.GLComputeShaderList 'GLOFC.GL4.GLComputeShaderList')  
***
# Constructors
<a name='GLOFC_GL4_GLRenderProgramSortedList_GLRenderProgramSortedList()'></a>
***
### GLRenderProgramSortedList.GLRenderProgramSortedList() Constructor
Create a render program sorted list
```csharp
public GLRenderProgramSortedList();
```
  
***
# Properties
<a name='GLOFC_GL4_GLRenderProgramSortedList_this_string_'></a>
***
### GLRenderProgramSortedList.this[string] Property
Find the render item by name
```csharp
public GLOFC.GL4.IGLRenderableItem this[string renderitem] { get; }
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_this_string__renderitem'></a>
`renderitem` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Property Value
[IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')
  
***
# Methods
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem_bool)'></a>
***
### GLRenderProgramSortedList.Add(IGLProgramShader, IGLRenderableItem, bool) Method
Add a shader and renderable item to the list
```csharp
public void Add(GLOFC.GL4.IGLProgramShader prog, GLOFC.GL4.IGLRenderableItem renderableitem, bool atend=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem_bool)_prog'></a>
`prog` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
Shader program
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem_bool)_renderableitem'></a>
`renderableitem` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
The render to execute under this shader
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem_bool)_atend'></a>
`atend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Force the render to be the last in the current queue. If false, and a shader already is in the queue, then its placed at the end of that shader list.
  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_Operations_GLOperationsBase_bool)'></a>
***
### GLRenderProgramSortedList.Add(IGLProgramShader, GLOperationsBase, bool) Method
Add an operation at the end of the list of a particular shader. 
```csharp
public void Add(GLOFC.GL4.IGLProgramShader shader, GLOFC.GL4.Operations.GLOperationsBase operation, bool atend=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_Operations_GLOperationsBase_bool)_shader'></a>
`shader` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
Shader to associate the operation with
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_Operations_GLOperationsBase_bool)_operation'></a>
`operation` [GLOperationsBase](GL4.Operations.GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase')  
Operation
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_Operations_GLOperationsBase_bool)_atend'></a>
`atend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Force the operation to be the last in the current queue. If false, and a shader already is in the queue, then its placed at the end of that shader list.
  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_string_GLOFC_GL4_IGLRenderableItem_bool)'></a>
***
### GLRenderProgramSortedList.Add(IGLProgramShader, string, IGLRenderableItem, bool) Method
Add a shader and renderable item to the list
```csharp
public void Add(GLOFC.GL4.IGLProgramShader prog, string name, GLOFC.GL4.IGLRenderableItem renderableitem, bool atend=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_string_GLOFC_GL4_IGLRenderableItem_bool)_prog'></a>
`prog` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
Shader program
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_string_GLOFC_GL4_IGLRenderableItem_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of renderable item, may be null in which case it will automatically be named
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_string_GLOFC_GL4_IGLRenderableItem_bool)_renderableitem'></a>
`renderableitem` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
The render to execute under this shader
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_IGLProgramShader_string_GLOFC_GL4_IGLRenderableItem_bool)_atend'></a>
`atend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Force the render to be the last in the current queue. If false, and a shader already is in the queue, then its placed at the end of that shader list.
  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_Operations_GLOperationsBase)'></a>
***
### GLRenderProgramSortedList.Add(GLOperationsBase) Method
Add a operation, always at the end of the current list of renders. Operation is added in the shader slot.
```csharp
public void Add(GLOFC.GL4.Operations.GLOperationsBase operation);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_Operations_GLOperationsBase)_operation'></a>
`operation` [GLOperationsBase](GL4.Operations.GLOperationsBase 'GLOFC.GL4.Operations.GLOperationsBase')  
  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_Shaders_GLShaderCompute)'></a>
***
### GLRenderProgramSortedList.Add(GLShaderCompute) Method
Add a compute shader at the end of the list
```csharp
public void Add(GLOFC.GL4.Shaders.GLShaderCompute computeshader);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Add(GLOFC_GL4_Shaders_GLShaderCompute)_computeshader'></a>
`computeshader` [GLShaderCompute](GL4.Shaders.GLShaderCompute 'GLOFC.GL4.Shaders.GLShaderCompute')  
  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Clear()'></a>
***
### GLRenderProgramSortedList.Clear() Method
Clear the render queue
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Contains(string)'></a>
***
### GLRenderProgramSortedList.Contains(string) Method
Does the render queue contain this named render
```csharp
public bool Contains(string renderitem);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Contains(string)_renderitem'></a>
`renderitem` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Remove(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem)'></a>
***
### GLRenderProgramSortedList.Remove(IGLProgramShader, IGLRenderableItem) Method
Remove the shader/render item
```csharp
public bool Remove(GLOFC.GL4.IGLProgramShader prog, GLOFC.GL4.IGLRenderableItem r);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Remove(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem)_prog'></a>
`prog` [IGLProgramShader](GL4.IGLProgramShader 'GLOFC.GL4.IGLProgramShader')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Remove(GLOFC_GL4_IGLProgramShader_GLOFC_GL4_IGLRenderableItem)_r'></a>
`r` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Remove(GLOFC_GL4_IGLRenderableItem)'></a>
***
### GLRenderProgramSortedList.Remove(IGLRenderableItem) Method
Remove the render from the list
```csharp
public bool Remove(GLOFC.GL4.IGLRenderableItem r);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Remove(GLOFC_GL4_IGLRenderableItem)_r'></a>
`r` [IGLRenderableItem](GL4.IGLRenderableItem 'GLOFC.GL4.IGLRenderableItem')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Render(GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_bool)'></a>
***
### GLRenderProgramSortedList.Render(GLRenderState, GLMatrixCalc, bool) Method
Execute the render list, given the render state, matrix calc. Optional verbose debug output mode 
```csharp
public void Render(GLOFC.GL4.GLRenderState currentstate, GLOFC.GLMatrixCalc c, bool verbose=false);
```
##### Parameters
<a name='GLOFC_GL4_GLRenderProgramSortedList_Render(GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_bool)_currentstate'></a>
`currentstate` [GLRenderState](GL4.GLRenderState 'GLOFC.GL4.GLRenderState')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Render(GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_bool)_c'></a>
`c` [GLMatrixCalc](GLMatrixCalc 'GLOFC.GLMatrixCalc')  
  
<a name='GLOFC_GL4_GLRenderProgramSortedList_Render(GLOFC_GL4_GLRenderState_GLOFC_GLMatrixCalc_bool)_verbose'></a>
`verbose` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
