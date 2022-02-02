##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### IGLControlAnimation Interface
Interface for Animators  
```csharp
public interface IGLControlAnimation
```

Derived  
&#8627; [GLControlAnimateTimeBase](GL4.Controls.GLControlAnimateTimeBase 'GLOFC.GL4.Controls.GLControlAnimateTimeBase')  
***
# Properties
<a name='GLOFC_GL4_Controls_IGLControlAnimation_FinishAction'></a>
***
### IGLControlAnimation.FinishAction Property
Called on removal/end of animation
```csharp
System.Action<GLOFC.GL4.Controls.IGLControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> FinishAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IGLControlAnimation](GLOFC_GL4_Controls_IGLControlAnimation 'GLOFC.GL4.Controls.IGLControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_IGLControlAnimation_StartAction'></a>
***
### IGLControlAnimation.StartAction Property
Called at start of animation 
```csharp
System.Action<GLOFC.GL4.Controls.IGLControlAnimation,GLOFC.GL4.Controls.GLBaseControl,ulong> StartAction { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[IGLControlAnimation](GLOFC_GL4_Controls_IGLControlAnimation 'GLOFC.GL4.Controls.IGLControlAnimation')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
***
# Methods
<a name='GLOFC_GL4_Controls_IGLControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)'></a>
***
### IGLControlAnimation.Animate(GLBaseControl, ulong) Method
Perform animation on control at this time.
```csharp
void Animate(GLOFC.GL4.Controls.GLBaseControl cs, ulong timems);
```
##### Parameters
<a name='GLOFC_GL4_Controls_IGLControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_cs'></a>
`cs` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
  
<a name='GLOFC_GL4_Controls_IGLControlAnimation_Animate(GLOFC_GL4_Controls_GLBaseControl_ulong)_timems'></a>
`timems` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
  
  
