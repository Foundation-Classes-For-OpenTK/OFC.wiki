##### [GLOFC](index 'index')
#### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### AnimateTimeBase Class
Animation Time Base class to provide most of the animation control logic  
```csharp
public abstract class AnimateTimeBase :
GLOFC.GL4.Controls.IControlAnimation
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AnimateTimeBase  

Derived  
&#8627; [AnimateOpacity](GL4.Controls.AnimateOpacity 'GLOFC.GL4.Controls.AnimateOpacity')  
&#8627; [AnimateScale](GL4.Controls.AnimateScale 'GLOFC.GL4.Controls.AnimateScale')  
&#8627; [AnimateSize](GL4.Controls.AnimateSize 'GLOFC.GL4.Controls.AnimateSize')  
&#8627; [AnimateTranslate](GL4.Controls.AnimateTranslate 'GLOFC.GL4.Controls.AnimateTranslate')  

Implements [IControlAnimation](GL4.Controls.IControlAnimation 'GLOFC.GL4.Controls.IControlAnimation')  
***
# Constructors
<a name='GLOFC_GL4_Controls_AnimateTimeBase_AnimateTimeBase(ulong_ulong_bool_bool)'></a>
***
### AnimateTimeBase.AnimateTimeBase(ulong, ulong, bool, bool) Constructor
Construct an Animator 
```csharp
public AnimateTimeBase(ulong startime, ulong endtime, bool deltatime, bool removeafterend=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_AnimateTimeBase(ulong_ulong_bool_bool)_startime'></a>
`startime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time, either absolute or delta from next tick
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_AnimateTimeBase(ulong_ulong_bool_bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End time, either absolute or delta from next tick
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_AnimateTimeBase(ulong_ulong_bool_bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Delta time indicator, true if times are delta from next tick
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_AnimateTimeBase(ulong_ulong_bool_bool)_removeafterend'></a>
`removeafterend` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True to remove animator from control at end of animation
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_AnimateTimeBase_State'></a>
***
### AnimateTimeBase.State Field
Animation state
```csharp
public StateType State;
```
##### Field Value
[StateType](GL4.Controls.AnimateTimeBase#GLOFC.GL4.Controls.AnimateTimeBase.StateType 'GLOFC.GL4.Controls.AnimateTimeBase.StateType')
  
***
# Properties
<a name='GLOFC_GL4_Controls_AnimateTimeBase_DeltaTime'></a>
***
### AnimateTimeBase.DeltaTime Property
Indicate if Start/End time is deltas from now, or absolute time (false). Cleared on first tick when start/end time becomes absolute
```csharp
public bool DeltaTime { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_EndTime'></a>
***
### AnimateTimeBase.EndTime Property
End of time of animation  
           After the first tick it is absolute time, before can be delta from now, or absolute  
           
```csharp
public ulong EndTime { get; set; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_FinishAction'></a>
***
### AnimateTimeBase.FinishAction Property
Callback, called on end animation with animator, control and current time
```csharp
public System.Action<GLOFC.GL4.Controls.IControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IControlAnimation](GLOFC_GL4_Controls_IControlAnimation 'GLOFC.GL4.Controls.IControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')

Implements [FinishAction](GL4.Controls.IControlAnimation#GLOFC.GL4.Controls.IControlAnimation.FinishAction 'GLOFC.GL4.Controls.IControlAnimation.FinishAction')  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_RemoveAfterEnd'></a>
***
### AnimateTimeBase.RemoveAfterEnd Property
Remove animation after execution from control 
```csharp
public bool RemoveAfterEnd { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StartAction'></a>
***
### AnimateTimeBase.StartAction Property
Callback, called on start animation with animator, control and current time 
```csharp
public System.Action<GLOFC.GL4.Controls.IControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IControlAnimation](GLOFC_GL4_Controls_IControlAnimation 'GLOFC.GL4.Controls.IControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')

Implements [StartAction](GL4.Controls.IControlAnimation#GLOFC.GL4.Controls.IControlAnimation.StartAction 'GLOFC.GL4.Controls.IControlAnimation.StartAction')  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StartTime'></a>
***
### AnimateTimeBase.StartTime Property
Start time of animation.   
           After the first tick it is absolute time, before can be delta from now, or absolute  
           
```csharp
public ulong StartTime { get; set; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
***
# Methods
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)'></a>
***
### AnimateTimeBase.Animate(GLBaseControl, ulong) Method
Perform animation on control at this time in ms. Called internally by Control.Animate  
           Animation is performed on a system tick by calling GLControlDisplay.Animate(timestamp);  
           
```csharp
public void Animate(GLOFC.GL4.Controls.GLBaseControl cs, ulong timems);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_timems'></a>
`timems` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
  

Implements [Animate(GLBaseControl, ulong)](GLOFC_GL4_Controls_IControlAnimation#GLOFC_GL4_Controls_IControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong) 'GLOFC.GL4.Controls.IControlAnimation.Animate(GLOFC.GL4.Controls.GLBaseControl, ulong)')  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_End(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateTimeBase.End(GLBaseControl) Method
At end of animation call. Used by animation system internally. 
```csharp
protected abstract void End(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_End(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Middle(GLOFC_GL4_Controls_GLBaseControl_double)'></a>
***
### AnimateTimeBase.Middle(GLBaseControl, double) Method
In middle of animation call. delta is from 0 to 1. Used by animation system internally. 
```csharp
protected abstract void Middle(GLOFC.GL4.Controls.GLBaseControl cs, double delta);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Middle(GLOFC_GL4_Controls_GLBaseControl_double)_delta'></a>
`delta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Restart(ulong_ulong_bool)'></a>
***
### AnimateTimeBase.Restart(ulong, ulong, bool) Method
Restart the animation. May be done in FinishAction if required.
```csharp
public void Restart(ulong startime, ulong endtime, bool deltatime);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Restart(ulong_ulong_bool)_startime'></a>
`startime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
Start time, either absolute or delta from next tick
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Restart(ulong_ulong_bool)_endtime'></a>
`endtime` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
End time, either absolute or delta from next tick
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Restart(ulong_ulong_bool)_deltatime'></a>
`deltatime` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Delta time indicator, true if times are delta from next tick
  
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Start(GLOFC_GL4_Controls_GLBaseControl)'></a>
***
### AnimateTimeBase.Start(GLBaseControl) Method
Start animation call. Used by animation system internally. 
```csharp
protected abstract void Start(GLOFC.GL4.Controls.GLBaseControl cs);
```
##### Parameters
<a name='GLOFC_GL4_Controls_AnimateTimeBase_Start(GLOFC_GL4_Controls_GLBaseControl)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
  
***
# Enums
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StateType'></a>
***
### AnimateTimeBase.StateType Enum
Animation state
```csharp
public enum AnimateTimeBase.StateType

```
##### Fields
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StateType_Done'></a>
`Done` 2  
Animation done
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StateType_Running'></a>
`Running` 1  
Running
  
<a name='GLOFC_GL4_Controls_AnimateTimeBase_StateType_Waiting'></a>
`Waiting` 0  
Waiting to run 
  
  
