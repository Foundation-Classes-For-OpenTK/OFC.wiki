##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLCheckBoxBase Class
Base class for check boxes  
```csharp
public abstract class GLCheckBoxBase : GLOFC.GL4.Controls.GLButtonTextBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLImageBase](GLOFC_GL4_Controls_GLImageBase 'GLOFC.GL4.Controls.GLImageBase') &#129106; [GLButtonBase](GLOFC_GL4_Controls_GLButtonBase 'GLOFC.GL4.Controls.GLButtonBase') &#129106; [GLButtonTextBase](GLOFC_GL4_Controls_GLButtonTextBase 'GLOFC.GL4.Controls.GLButtonTextBase') &#129106; GLCheckBoxBase  

Derived  
&#8627; [GLCheckBox](GL4.Controls.GLCheckBox 'GLOFC.GL4.Controls.GLCheckBox')  
&#8627; [GLMenuItem](GL4.Controls.GLMenuItem 'GLOFC.GL4.Controls.GLMenuItem')  
***
# Properties
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckBoxBorderColor'></a>
***
### GLCheckBoxBase.CheckBoxBorderColor Property
Check box border color around square/round 
```csharp
public System.Drawing.Color CheckBoxBorderColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckBoxInnerColor'></a>
***
### GLCheckBoxBase.CheckBoxInnerColor Property
Check box color inside the square/round 
```csharp
public System.Drawing.Color CheckBoxInnerColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckChanged'></a>
***
### GLCheckBoxBase.CheckChanged Property
Callback on check changed 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> CheckChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckColor'></a>
***
### GLCheckBoxBase.CheckColor Property
Check colour (tick or dot) 
```csharp
public System.Drawing.Color CheckColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_Checked'></a>
***
### GLCheckBoxBase.Checked Property
Is in Checked state?  Setting it causes the CheckChanged event
```csharp
public bool Checked { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckedNoChangeEvent'></a>
***
### GLCheckBoxBase.CheckedNoChangeEvent Property
Is in Checked state?  Setting it does not cause the CheckChanged event
```csharp
public bool CheckedNoChangeEvent { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckOnClick'></a>
***
### GLCheckBoxBase.CheckOnClick Property
Check set on click 
```csharp
public bool CheckOnClick { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckState'></a>
***
### GLCheckBoxBase.CheckState Property
Current check state. Setting it causes the CheckChanged event 
```csharp
public GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType CheckState { get; set; }
```
##### Property Value
[CheckStateType](GL4.Controls.GLCheckBoxBase#GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType 'GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckStateNoChangeEvent'></a>
***
### GLCheckBoxBase.CheckStateNoChangeEvent Property
Current check state. Setting it does not cause the CheckChanged event 
```csharp
public GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType CheckStateNoChangeEvent { get; set; }
```
##### Property Value
[CheckStateType](GL4.Controls.GLCheckBoxBase#GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType 'GLOFC.GL4.Controls.GLCheckBoxBase.CheckStateType')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_Click'></a>
***
### GLCheckBoxBase.Click Property
Callback on click 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> Click { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_GroupRadioButton'></a>
***
### GLCheckBoxBase.GroupRadioButton Property
Is in a radio button group, grouped by the parent class
```csharp
public bool GroupRadioButton { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_UserCanOnlyCheck'></a>
***
### GLCheckBoxBase.UserCanOnlyCheck Property
Can only check the control, and cannot uncheck it 
```csharp
public bool UserCanOnlyCheck { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_OnClick()'></a>
***
### GLCheckBoxBase.OnClick() Method
Call to perform Click functionality  
```csharp
public virtual void OnClick();
```
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckStateType'></a>
***
### GLCheckBoxBase.CheckStateType Enum
Check state of checkbox 
```csharp
public enum GLCheckBoxBase.CheckStateType

```
##### Fields
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckStateType_Checked'></a>
`Checked` 1  
Checked 
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckStateType_Indeterminate'></a>
`Indeterminate` 2  
Indeterminate 
  
<a name='GLOFC_GL4_Controls_GLCheckBoxBase_CheckStateType_Unchecked'></a>
`Unchecked` 0  
Unchecked 
  
  
