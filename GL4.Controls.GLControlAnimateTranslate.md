##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLControlAnimateTranslate Class
Animator to move control  
```csharp
public class GLControlAnimateTranslate : GLOFC.GL4.Controls.GLControlAnimateTimeBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLControlAnimateTimeBase](GLOFC_GL4_Controls_GLControlAnimateTimeBase 'GLOFC.GL4.Controls.GLControlAnimateTimeBase') &#129106; GLControlAnimateTranslate  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)'></a>
***
### GLControlAnimateTranslate.GLControlAnimateTranslate(ulong, ulong, bool, Point, Nullable&lt;Point&gt;, bool) Constructor
Construct a translate animation  
```csharp
public GLControlAnimateTranslate(ulong starttime, ulong endtime, bool deltatime, System.Drawing.Point target, System.Nullable<System.Drawing.Point> begin=null, bool removeafterend=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_starttime'></a>
`starttime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End Time
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if start/end is delta time from next tick
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_target'></a>
`target` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Target point to go
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_begin'></a>
`begin` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional beginning point. If null, animate from current control position
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_GLControlAnimateTranslate(ulong_ulong_bool_System_Drawing_Point_System_Nullable_System_Drawing_Point__bool)_removeafterend'></a>
`removeafterend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Remove animation from control at end
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Target'></a>
***
### GLControlAnimateTranslate.Target Property
Target point to go to
```csharp
public System.Drawing.Point Target { get; set; }
```
##### Property Value
[System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_End(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLControlAnimateTranslate.End(GLBaseControl) Method
At end of animation call. Used by animation system internally. 
```csharp
protected override void End(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_End(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Middle(GLOFC_GL4_Controls_GLBaseControl_double)'></a>
***
### GLControlAnimateTranslate.Middle(GLBaseControl, double) Method
In middle of animation call. delta is from 0 to 1. Used by animation system internally. 
```csharp
protected override void Middle(GLOFC.GL4.Controls.GLBaseControl cs, double delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_delta'></a>
`delta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Start(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLControlAnimateTranslate.Start(GLBaseControl) Method
Start animation call. Used by animation system internally. 
```csharp
protected override void Start(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateTranslate_Start(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
