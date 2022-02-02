##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLTextBoxAutoComplete Class
A single line text box control with autocomplete  
Set InErrorCondition if required, next text entry will clear text box.  
```csharp
public class GLTextBoxAutoComplete : GLOFC.GL4.Controls.GLMultiLineTextBox
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') &#129106; [GLMultiLineTextBox](GLOFC_GL4_Controls_GLMultiLineTextBox 'GLOFC.GL4.Controls.GLMultiLineTextBox') &#129106; GLTextBoxAutoComplete  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_GLTextBoxAutoComplete()'></a>
***
### GLTextBoxAutoComplete.GLTextBoxAutoComplete() Constructor
Default constructor 
```csharp
public GLTextBoxAutoComplete();
```
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_GLTextBoxAutoComplete(string_System_Drawing_Rectangle_string)'></a>
***
### GLTextBoxAutoComplete.GLTextBoxAutoComplete(string, Rectangle, string) Constructor
Constructor with name, bounds and optional text 
```csharp
public GLTextBoxAutoComplete(string name, System.Drawing.Rectangle pos, string text="");
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_GLTextBoxAutoComplete(string_System_Drawing_Rectangle_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_GLTextBoxAutoComplete(string_System_Drawing_Rectangle_string)_pos'></a>
`pos` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_GLTextBoxAutoComplete(string_System_Drawing_Rectangle_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_AutoCompleteInitialDelay'></a>
***
### GLTextBoxAutoComplete.AutoCompleteInitialDelay Property
Delay in ms before autocomplete starts
```csharp
public int AutoCompleteInitialDelay { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_ListBox'></a>
***
### GLTextBoxAutoComplete.ListBox Property
List box for autocomplete. For Themeing
```csharp
public GLOFC.GL4.Controls.GLListBox ListBox { get; set; }
```
##### Property Value
[GLListBox](GL4.Controls.GLListBox 'GLOFC.GL4.Controls.GLListBox')
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_PerformAutoCompleteInThread'></a>
***
### GLTextBoxAutoComplete.PerformAutoCompleteInThread Property
Callback to collect a list, into the sorted set, of autocomplete texts guided by string  
           Fired in a thread, first before UI perform
```csharp
public System.Action<string,GLOFC.GL4.Controls.GLTextBoxAutoComplete,System.Collections.Generic.SortedSet<string>> PerformAutoCompleteInThread { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLTextBoxAutoComplete](GLOFC_GL4_Controls_GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Collections.Generic.SortedSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.SortedSet-1 'System.Collections.Generic.SortedSet`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.SortedSet-1 'System.Collections.Generic.SortedSet`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_PerformAutoCompleteInUIThread'></a>
***
### GLTextBoxAutoComplete.PerformAutoCompleteInUIThread Property
Callback to collect a list, into the sorted set, of autocomplete texts guided by string  
           Fired in the UI thread, after the thread perform
```csharp
public System.Action<string,GLOFC.GL4.Controls.GLTextBoxAutoComplete,System.Collections.Generic.SortedSet<string>> PerformAutoCompleteInUIThread { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[GLTextBoxAutoComplete](GLOFC_GL4_Controls_GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')[System.Collections.Generic.SortedSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.SortedSet-1 'System.Collections.Generic.SortedSet`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.SortedSet-1 'System.Collections.Generic.SortedSet`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-3 'System.Action`3')
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_SelectedEntry'></a>
***
### GLTextBoxAutoComplete.SelectedEntry Property
Callback. Run when use hits return or clicks on an autocompleted item in drop down, runs in the UI thread
```csharp
public System.Action<GLOFC.GL4.Controls.GLTextBoxAutoComplete> SelectedEntry { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLTextBoxAutoComplete](GLOFC_GL4_Controls_GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_AutoComplete(string)'></a>
***
### GLTextBoxAutoComplete.AutoComplete(string) Method
Ask for autocomplete on this string 
```csharp
public void AutoComplete(string autocomplete);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_AutoComplete(string)_autocomplete'></a>
`autocomplete` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLTextBoxAutoComplete_CancelAutoComplete()'></a>
***
### GLTextBoxAutoComplete.CancelAutoComplete() Method
Cancel the autocomplete.  
```csharp
public void CancelAutoComplete();
```
  
