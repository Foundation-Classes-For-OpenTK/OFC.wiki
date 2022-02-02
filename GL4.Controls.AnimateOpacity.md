##### [GLOFC](index 'index')
#### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### AnimateOpacity Class
Animator for Opacity. Top level controls only.  
```csharp
public class AnimateOpacity : GLOFC.GL4.Controls.AnimateTimeBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AnimateTimeBase](GLOFC_GL4_Controls_AnimateTimeBase 'GLOFC.GL4.Controls.AnimateTimeBase') &#129106; AnimateOpacity  
***
# Constructors
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)'></a>
***
### AnimateOpacity.AnimateOpacity(ulong, ulong, bool, float, Nullable&lt;float&gt;, bool) Constructor
Construct opacity animation  
```csharp
public AnimateOpacity(ulong starttime, ulong endtime, bool deltatime, float target, System.Nullable<float> begin=null, bool removeafterend=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_starttime'></a>
`starttime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End Time
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if start/end is delta time from next tick
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_target'></a>
`target` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Target opacity to go to
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_begin'></a>
`begin` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional beginning opacity. If null, animate from current control opacity
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_AnimateOpacity(ulong_ulong_bool_float_System_Nullable_float__bool)_removeafterend'></a>
`removeafterend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Remove animation from control at end
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_AnimateOpacity_Begin'></a>
***
### AnimateOpacity.Begin Property
Beginning opacity. May be null which indicates animation has not started and will animate from current opacity.
```csharp
public System.Nullable<float> Begin { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_Target'></a>
***
### AnimateOpacity.Target Property
Target opacity to go to
```csharp
public float Target { get; set; }
```
##### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
***
# Methods
<a name='GLOFC_GL4_Controls_AnimateOpacity_End(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateOpacity.End(GLBaseControl) Method
At end of animation call. Used by animation system internally. 
```csharp
protected override void End(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateOpacity_End(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_Middle(GLOFC_GL4_Controls_GLBaseControl_double)'></a>
***
### AnimateOpacity.Middle(GLBaseControl, double) Method
In middle of animation call. delta is from 0 to 1. Used by animation system internally. 
```csharp
protected override void Middle(GLOFC.GL4.Controls.GLBaseControl cs, double delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateOpacity_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_delta'></a>
`delta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GL4_Controls_AnimateOpacity_Start(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateOpacity.Start(GLBaseControl) Method
Start animation call. Used by animation system internally. 
```csharp
protected override void Start(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateOpacity_Start(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
