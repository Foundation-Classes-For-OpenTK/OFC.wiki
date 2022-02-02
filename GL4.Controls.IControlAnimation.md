##### [GLOFC](index 'index')
#### [GLOFC.GL4.Controls](index#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### IControlAnimation Interface
Interface for Animators  
```csharp
public interface IControlAnimation
```

Derived  
&#8627; [AnimateTimeBase](GL4.Controls.AnimateTimeBase 'GLOFC.GL4.Controls.AnimateTimeBase')  
***
# Properties
<a name='GLOFC_GL4_Controls_IControlAnimation_FinishAction'></a>
***
### IControlAnimation.FinishAction Property
Called on removal/end of animation
```csharp
System.Action<GLOFC.GL4.Controls.IControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IControlAnimation](GLOFC_GL4_Controls_IControlAnimation 'GLOFC.GL4.Controls.IControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_IControlAnimation_StartAction'></a>
***
### IControlAnimation.StartAction Property
Called at start of animation 
```csharp
System.Action<GLOFC.GL4.Controls.IControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IControlAnimation](GLOFC_GL4_Controls_IControlAnimation 'GLOFC.GL4.Controls.IControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
***
# Methods
<a name='GLOFC_GL4_Controls_IControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)'></a>
***
### IControlAnimation.Animate(GLBaseControl, ulong) Method
Perform animation on control at this time.
```csharp
void Animate(GLOFC.GL4.Controls.GLBaseControl cs, ulong timems);
```
##### Parameters
<a name='GLOFC_GL4_Controls_IControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_IControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_timems'></a>
`timems` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
  
  
