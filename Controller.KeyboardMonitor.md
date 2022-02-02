##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Controller](GLOFC-Class-List#GLOFC_Controller 'GLOFC.Controller')
***
### KeyboardMonitor Class
Keyboard monitor - used to track keypresses  
```csharp
public class KeyboardMonitor
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; KeyboardMonitor  
***
# Properties
<a name='GLOFC_Controller_KeyboardMonitor_Alt'></a>
***
### KeyboardMonitor.Alt Property
Alt down 
```csharp
public bool Alt { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_Controller_KeyboardMonitor_Ctrl'></a>
***
### KeyboardMonitor.Ctrl Property
Control down 
```csharp
public bool Ctrl { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_Controller_KeyboardMonitor_Shift'></a>
***
### KeyboardMonitor.Shift Property
Shift down 
```csharp
public bool Shift { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_Controller_KeyboardMonitor_ClearHasBeenPressed()'></a>
***
### KeyboardMonitor.ClearHasBeenPressed() Method
Clear all pressed keys 
```csharp
public void ClearHasBeenPressed();
```
  
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)'></a>
***
### KeyboardMonitor.HasBeenPressed(ShiftState, Keys[]) Method
Are any keys pressed and in this state, remove from list saying it has been pressed. 
```csharp
public int HasBeenPressed(GLOFC.Controller.KeyboardMonitor.ShiftState state, params System.Windows.Forms.Keys[] keys);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)_state'></a>
`state` [ShiftState](Controller.KeyboardMonitor#GLOFC.Controller.KeyboardMonitor.ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')  
  
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)_keys'></a>
`keys` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(System_Windows_Forms_Keys_GLOFC_Controller_KeyboardMonitor_ShiftState)'></a>
***
### KeyboardMonitor.HasBeenPressed(Keys, ShiftState) Method
Is key pressed and in this state, remove from list saying it has been pressed.
```csharp
public bool HasBeenPressed(System.Windows.Forms.Keys key, GLOFC.Controller.KeyboardMonitor.ShiftState state);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(System_Windows_Forms_Keys_GLOFC_Controller_KeyboardMonitor_ShiftState)_key'></a>
`key` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(System_Windows_Forms_Keys_GLOFC_Controller_KeyboardMonitor_ShiftState)_state'></a>
`state` [ShiftState](Controller.KeyboardMonitor#GLOFC.Controller.KeyboardMonitor.ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(System_Windows_Forms_Keys__)'></a>
***
### KeyboardMonitor.HasBeenPressed(Keys[]) Method
Are keys pressed, return index and state  
```csharp
public System.Tuple<int,GLOFC.Controller.KeyboardMonitor.ShiftState> HasBeenPressed(params System.Windows.Forms.Keys[] keys);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_HasBeenPressed(System_Windows_Forms_Keys__)_keys'></a>
`keys` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ShiftState](GLOFC_Controller_KeyboardMonitor#GLOFC_Controller_KeyboardMonitor_ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsAnyCurrentlyOrHasBeenPressed()'></a>
***
### KeyboardMonitor.IsAnyCurrentlyOrHasBeenPressed() Method
Are any keys pressed or been pressed 
```csharp
public bool IsAnyCurrentlyOrHasBeenPressed();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsAnyCurrentlyPressed()'></a>
***
### KeyboardMonitor.IsAnyCurrentlyPressed() Method
Are any keys pressed 
```csharp
public bool IsAnyCurrentlyPressed();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys)'></a>
***
### KeyboardMonitor.IsCurrentlyPressed(ShiftState, Keys) Method
Is key currently pressed and in this state 
```csharp
public bool IsCurrentlyPressed(GLOFC.Controller.KeyboardMonitor.ShiftState state, System.Windows.Forms.Keys key);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys)_state'></a>
`state` [ShiftState](Controller.KeyboardMonitor#GLOFC.Controller.KeyboardMonitor.ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys)_key'></a>
`key` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)'></a>
***
### KeyboardMonitor.IsCurrentlyPressed(ShiftState, Keys[]) Method
Is any keys currently pressed and in this shift state, return index into first key found which is down 
```csharp
public int IsCurrentlyPressed(GLOFC.Controller.KeyboardMonitor.ShiftState state, params System.Windows.Forms.Keys[] keys);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)_state'></a>
`state` [ShiftState](Controller.KeyboardMonitor#GLOFC.Controller.KeyboardMonitor.ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(GLOFC_Controller_KeyboardMonitor_ShiftState_System_Windows_Forms_Keys__)_keys'></a>
`keys` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(System_Windows_Forms_Keys)'></a>
***
### KeyboardMonitor.IsCurrentlyPressed(Keys) Method
Is key currently pressed, if so, return state.  if not, return null 
```csharp
public System.Nullable<GLOFC.Controller.KeyboardMonitor.ShiftState> IsCurrentlyPressed(System.Windows.Forms.Keys key);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(System_Windows_Forms_Keys)_key'></a>
`key` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
##### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ShiftState](GLOFC_Controller_KeyboardMonitor#GLOFC_Controller_KeyboardMonitor_ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(System_Windows_Forms_Keys__)'></a>
***
### KeyboardMonitor.IsCurrentlyPressed(Keys[]) Method
Is any keys currently pressed, if so, return shift state of first key found 
```csharp
public System.Nullable<GLOFC.Controller.KeyboardMonitor.ShiftState> IsCurrentlyPressed(params System.Windows.Forms.Keys[] keys);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_IsCurrentlyPressed(System_Windows_Forms_Keys__)_keys'></a>
`keys` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
##### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ShiftState](GLOFC_Controller_KeyboardMonitor#GLOFC_Controller_KeyboardMonitor_ShiftState 'GLOFC.Controller.KeyboardMonitor.ShiftState')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyDown(bool_bool_bool_System_Windows_Forms_Keys)'></a>
***
### KeyboardMonitor.KeyDown(bool, bool, bool, Keys) Method
Call during keydown event in key handler 
```csharp
public void KeyDown(bool c, bool s, bool a, System.Windows.Forms.Keys keycode);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_KeyDown(bool_bool_bool_System_Windows_Forms_Keys)_c'></a>
`c` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyDown(bool_bool_bool_System_Windows_Forms_Keys)_s'></a>
`s` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyDown(bool_bool_bool_System_Windows_Forms_Keys)_a'></a>
`a` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyDown(bool_bool_bool_System_Windows_Forms_Keys)_keycode'></a>
`keycode` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyUp(bool_bool_bool_System_Windows_Forms_Keys)'></a>
***
### KeyboardMonitor.KeyUp(bool, bool, bool, Keys) Method
Call during keyup event in key handler 
```csharp
public void KeyUp(bool c, bool s, bool a, System.Windows.Forms.Keys keycode);
```
##### Parameters
<a name='GLOFC_Controller_KeyboardMonitor_KeyUp(bool_bool_bool_System_Windows_Forms_Keys)_c'></a>
`c` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyUp(bool_bool_bool_System_Windows_Forms_Keys)_s'></a>
`s` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyUp(bool_bool_bool_System_Windows_Forms_Keys)_a'></a>
`a` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_Controller_KeyboardMonitor_KeyUp(bool_bool_bool_System_Windows_Forms_Keys)_keycode'></a>
`keycode` [System.Windows.Forms.Keys](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Forms.Keys 'System.Windows.Forms.Keys')  
  
  
<a name='GLOFC_Controller_KeyboardMonitor_Reset()'></a>
***
### KeyboardMonitor.Reset() Method
Reset the key pressed system 
```csharp
public void Reset();
```
  
***
# Enums
<a name='GLOFC_Controller_KeyboardMonitor_ShiftState'></a>
***
### KeyboardMonitor.ShiftState Enum
Shift keys state 
```csharp
public enum KeyboardMonitor.ShiftState

```
##### Fields
<a name='GLOFC_Controller_KeyboardMonitor_ShiftState_Alt'></a>
`Alt` 4  
Alt 
  
<a name='GLOFC_Controller_KeyboardMonitor_ShiftState_Ctrl'></a>
`Ctrl` 2  
Ctrl 
  
<a name='GLOFC_Controller_KeyboardMonitor_ShiftState_None'></a>
`None` 0  
None 
  
<a name='GLOFC_Controller_KeyboardMonitor_ShiftState_Shift'></a>
`Shift` 1  
Shift 
  
  
