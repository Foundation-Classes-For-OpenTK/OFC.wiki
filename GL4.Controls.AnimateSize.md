##### [GLOFC](index 'index')
#### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### AnimateSize Class
Animator for size  
```csharp
public class AnimateSize : GLOFC.GL4.Controls.AnimateTimeBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AnimateTimeBase](GLOFC_GL4_Controls_AnimateTimeBase 'GLOFC.GL4.Controls.AnimateTimeBase') &#129106; AnimateSize  
***
# Constructors
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)'></a>
***
### AnimateSize.AnimateSize(ulong, ulong, bool, Size, Nullable&lt;Size&gt;, bool) Constructor
Construct a translate animation  
```csharp
public AnimateSize(ulong starttime, ulong endtime, bool deltatime, System.Drawing.Size target, System.Nullable<System.Drawing.Size> begin=null, bool removeafterend=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_starttime'></a>
`starttime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time
  
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End Time
  
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if start/end is delta time from next tick
  
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_target'></a>
`target` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Target size to go to
  
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_begin'></a>
`begin` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Optional beginning size. If null, animate from current control size
  
<a name='GLOFC_GL4_Controls_AnimateSize_AnimateSize(ulong_ulong_bool_System_Drawing_Size_System_Nullable_System_Drawing_Size__bool)_removeafterend'></a>
`removeafterend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Remove animation from control at end
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_AnimateSize_Begin'></a>
***
### AnimateSize.Begin Property
Beginning size. May be null which indicates animation has not started and will animate from current size.
```csharp
public System.Nullable<System.Drawing.Size> Begin { get; set; }
```
##### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='GLOFC_GL4_Controls_AnimateSize_Target'></a>
***
### AnimateSize.Target Property
Target size to go to
```csharp
public System.Drawing.Size Target { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
***
# Methods
<a name='GLOFC_GL4_Controls_AnimateSize_End(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateSize.End(GLBaseControl) Method
At end of animation call. Used by animation system internally. 
```csharp
protected override void End(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateSize_End(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_AnimateSize_Middle(GLOFC_GL4_Controls_GLBaseControl_double)'></a>
***
### AnimateSize.Middle(GLBaseControl, double) Method
In middle of animation call. delta is from 0 to 1. Used by animation system internally. 
```csharp
protected override void Middle(GLOFC.GL4.Controls.GLBaseControl cs, double delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateSize_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_AnimateSize_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_delta'></a>
`delta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GL4_Controls_AnimateSize_Start(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateSize.Start(GLBaseControl) Method
Start animation call. Used by animation system internally. 
```csharp
protected override void Start(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateSize_Start(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
