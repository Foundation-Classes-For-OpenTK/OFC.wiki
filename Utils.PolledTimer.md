##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Utils](GLOFC-Class-List#GLOFC_Utils 'GLOFC.Utils')
***
### PolledTimer Class
A polled timer, handling as many timers as required.  
Used in GL Controls, and you must call PolledTimer.ProcessTimers() in your system tick to make the timers work.  
```csharp
public class PolledTimer :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PolledTimer  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
***
# Constructors
<a name='GLOFC_Utils_PolledTimer_PolledTimer()'></a>
***
### PolledTimer.PolledTimer() Constructor
Constructor 
```csharp
public PolledTimer();
```
  
<a name='GLOFC_Utils_PolledTimer_PolledTimer(int_System_Action_GLOFC_Utils_PolledTimer_long__int)'></a>
***
### PolledTimer.PolledTimer(int, Action&lt;PolledTimer,long&gt;, int) Constructor
Create and start a timer  
```csharp
public PolledTimer(int initialdelayms, System.Action<GLOFC.Utils.PolledTimer,long> tickaction, int repeatdelay=0);
```
##### Parameters
<a name='GLOFC_Utils_PolledTimer_PolledTimer(int_System_Action_GLOFC_Utils_PolledTimer_long__int)_initialdelayms'></a>
`initialdelayms` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Initial delay in ms
  
<a name='GLOFC_Utils_PolledTimer_PolledTimer(int_System_Action_GLOFC_Utils_PolledTimer_long__int)_tickaction'></a>
`tickaction` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[PolledTimer](GLOFC_Utils_PolledTimer 'GLOFC.Utils.PolledTimer')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
Timer action
  
<a name='GLOFC_Utils_PolledTimer_PolledTimer(int_System_Action_GLOFC_Utils_PolledTimer_long__int)_repeatdelay'></a>
`repeatdelay` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Repeat delay, 0 means no repeat
  
  
***
# Properties
<a name='GLOFC_Utils_PolledTimer_Running'></a>
***
### PolledTimer.Running Property
Is Timer running? 
```csharp
public bool Running { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_Utils_PolledTimer_Tag'></a>
***
### PolledTimer.Tag Property
Timer tag 
```csharp
public object Tag { get; set; }
```
##### Property Value
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')
  
<a name='GLOFC_Utils_PolledTimer_Tick'></a>
***
### PolledTimer.Tick Property
Timer callback 
```csharp
public System.Action<GLOFC.Utils.PolledTimer,long> Tick { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[PolledTimer](GLOFC_Utils_PolledTimer 'GLOFC.Utils.PolledTimer')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_Utils_PolledTimer_Time'></a>
***
### PolledTimer.Time Property
Time tick in ms 
```csharp
public ulong Time { get; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
<a name='GLOFC_Utils_PolledTimer_TimeNs'></a>
***
### PolledTimer.TimeNs Property
Time tick in ns 
```csharp
public ulong TimeNs { get; }
```
##### Property Value
[System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')
  
***
# Methods
<a name='GLOFC_Utils_PolledTimer_Dispose()'></a>
***
### PolledTimer.Dispose() Method
Dispose of timer.  
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  
<a name='GLOFC_Utils_PolledTimer_FireNow()'></a>
***
### PolledTimer.FireNow() Method
Fire now the timer 
```csharp
public void FireNow();
```
  
<a name='GLOFC_Utils_PolledTimer_ProcessTimers()'></a>
***
### PolledTimer.ProcessTimers() Method
Static call to process and fire timers, call in your main loop  
```csharp
public static void ProcessTimers();
```
  
<a name='GLOFC_Utils_PolledTimer_Start(int_int)'></a>
***
### PolledTimer.Start(int, int) Method
Start a timer  
Can call repeatedly on same timer during the period, just resets the time and starts the timer from now.  
```csharp
public void Start(int initialdelayms, int repeatdelay=0);
```
##### Parameters
<a name='GLOFC_Utils_PolledTimer_Start(int_int)_initialdelayms'></a>
`initialdelayms` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Initial delay in ms
  
<a name='GLOFC_Utils_PolledTimer_Start(int_int)_repeatdelay'></a>
`repeatdelay` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Repeat delay, 0 means no repeat
  
  
<a name='GLOFC_Utils_PolledTimer_Stop()'></a>
***
### PolledTimer.Stop() Method
Stop the timer.  
```csharp
public void Stop();
```
  
