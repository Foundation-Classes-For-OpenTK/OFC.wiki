##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLControlAnimateScale Class
Animator for ScaleWindow. Top level controls only.  
```csharp
public class GLControlAnimateScale : GLOFC.GL4.Controls.GLControlAnimateTimeBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLControlAnimateTimeBase](GLOFC_GL4_Controls_GLControlAnimateTimeBase 'GLOFC.GL4.Controls.GLControlAnimateTimeBase') &#129106; GLControlAnimateScale  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)'></a>
***
### GLControlAnimateScale.GLControlAnimateScale(ulong, ulong, bool, SizeF, Nullable&lt;SizeF&gt;, bool) Constructor
Construct scale animation  
```csharp
public GLControlAnimateScale(ulong starttime, ulong endtime, bool deltatime, System.Drawing.SizeF target, System.Nullable<System.Drawing.SizeF> begin=null, bool removeafterend=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_starttime'></a>
`starttime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End Time
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if start/end is delta time from next tick
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_target'></a>
`target` [System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')  
Target scale to go to
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_begin'></a>
`begin` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional beginning scale. If null, animate from current control scale
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_GLControlAnimateScale(ulong_ulong_bool_System_Drawing_SizeF_System_Nullable_System_Drawing_SizeF__bool)_removeafterend'></a>
`removeafterend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Remove animation from control at end
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Begin'></a>
***
### GLControlAnimateScale.Begin Property
Beginning scale. May be null which indicates animation has not started and will animate from current ScaleWindow.
```csharp
public System.Nullable<System.Drawing.SizeF> Begin { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Target'></a>
***
### GLControlAnimateScale.Target Property
Target scale to go to
```csharp
public System.Drawing.SizeF Target { get; set; }
```
##### Property Value
[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_End(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLControlAnimateScale.End(GLBaseControl) Method
At end of animation call. Used by animation system internally. 
```csharp
protected override void End(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_End(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Middle(GLOFC_GL4_Controls_GLBaseControl_double)'></a>
***
### GLControlAnimateScale.Middle(GLBaseControl, double) Method
In middle of animation call. delta is from 0 to 1. Used by animation system internally. 
```csharp
protected override void Middle(GLOFC.GL4.Controls.GLBaseControl cs, double delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_delta'></a>
`delta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Start(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### GLControlAnimateScale.Start(GLBaseControl) Method
Start animation call. Used by animation system internally. 
```csharp
protected override void Start(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLControlAnimateScale_Start(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
