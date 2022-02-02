##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLForm Class
A Form control  
Forms are usually placed below DisplayControl, but can act as movable controls inside other controls  
```csharp
public class GLForm : GLOFC.GL4.Controls.GLForeDisplayTextBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') &#129106; GLForm  

Derived  
&#8627; [GLFormConfigurable](GL4.Controls.GLFormConfigurable 'GLOFC.GL4.Controls.GLFormConfigurable')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLForm_GLForm()'></a>
***
### GLForm.GLForm() Constructor
Default constructor 
```csharp
public GLForm();
```
  
<a name='GLOFC_GL4_Controls_GLForm_GLForm(string_string_System_Drawing_Rectangle)'></a>
***
### GLForm.GLForm(string, string, Rectangle) Constructor
Constructor with name, title and bounds
```csharp
public GLForm(string name, string title, System.Drawing.Rectangle location);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLForm_GLForm(string_string_System_Drawing_Rectangle)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLForm_GLForm(string_string_System_Drawing_Rectangle)_title'></a>
`title` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLForm_GLForm(string_string_System_Drawing_Rectangle)_location'></a>
`location` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
  
***
# Fields
<a name='GLOFC_GL4_Controls_GLForm_FormClosed'></a>
***
### GLForm.FormClosed Field
Form has closed 
```csharp
public Action<GLForm> FormClosed;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLForm_FormClosing'></a>
***
### GLForm.FormClosing Field
Callback when user asks to close it. Set Handled = true to stop close
```csharp
public Action<GLForm,GLHandledArgs> FormClosing;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLHandledArgs](GLOFC_GLHandledArgs 'GLOFC.GLHandledArgs')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLForm_Shown'></a>
***
### GLForm.Shown Field
Callback when form shown 
```csharp
public Action<GLForm> Shown;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLForm_AutoSizeClientMargin'></a>
***
### GLForm.AutoSizeClientMargin Property
Autosize left/bottom client margin. Extra space to add left/bottom when autosizing 
```csharp
public System.Drawing.Size AutoSizeClientMargin { get; set; }
```
##### Property Value
[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')
  
<a name='GLOFC_GL4_Controls_GLForm_AutoSizeToTitle'></a>
***
### GLForm.AutoSizeToTitle Property
Autosize should take account of the title length 
```csharp
public bool AutoSizeToTitle { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResult'></a>
***
### GLForm.DialogResult Property
Dialog result from form 
```csharp
public GLOFC.GL4.Controls.GLForm.DialogResultEnum DialogResult { get; set; }
```
##### Property Value
[DialogResultEnum](GL4.Controls.GLForm#GLOFC.GL4.Controls.GLForm.DialogResultEnum 'GLOFC.GL4.Controls.GLForm.DialogResultEnum')
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultChanged'></a>
***
### GLForm.DialogResultChanged Property
Callback saying dialog result changed
```csharp
public System.Action<GLOFC.GL4.Controls.GLForm,GLOFC.GL4.Controls.GLForm.DialogResultEnum> DialogResultChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLForm](GLOFC_GL4_Controls_GLForm 'GLOFC.GL4.Controls.GLForm')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[DialogResultEnum](GLOFC_GL4_Controls_GLForm#GLOFC_GL4_Controls_GLForm_DialogResultEnum 'GLOFC.GL4.Controls.GLForm.DialogResultEnum')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLForm_FormShown'></a>
***
### GLForm.FormShown Property
Is from shown? 
```csharp
public bool FormShown { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_Moveable'></a>
***
### GLForm.Moveable Property
Is Movable by user 
```csharp
public bool Moveable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_Resizeable'></a>
***
### GLForm.Resizeable Property
Is Resizeable by user 
```csharp
public bool Resizeable { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_SetMinimumSizeOnAutoSize'></a>
***
### GLForm.SetMinimumSizeOnAutoSize Property
When set, Autosize should set MinimumSize to this on autosize, so the form can't be sized below this 
```csharp
public bool SetMinimumSizeOnAutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_ShowClose'></a>
***
### GLForm.ShowClose Property
Show close symbol
```csharp
public bool ShowClose { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_TabChangesFocus'></a>
***
### GLForm.TabChangesFocus Property
Tab will change focus of controls on form 
```csharp
public bool TabChangesFocus { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLForm_TitleBarHeight'></a>
***
### GLForm.TitleBarHeight Property
Title bar height computed
```csharp
public int TitleBarHeight { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLForm_Close()'></a>
***
### GLForm.Close() Method
Close form. May not close if FormClosing denies it 
```csharp
public void Close();
```
  
<a name='GLOFC_GL4_Controls_GLForm_ForceClose()'></a>
***
### GLForm.ForceClose() Method
Force a close 
```csharp
public void ForceClose();
```
  
<a name='GLOFC_GL4_Controls_GLForm_OnClose(GLOFC_GLHandledArgs)'></a>
***
### GLForm.OnClose(GLHandledArgs) Method
Called on close request. Override if required in derived classes 
```csharp
public virtual void OnClose(GLOFC.GLHandledArgs e);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLForm_OnClose(GLOFC_GLHandledArgs)_e'></a>
`e` [GLHandledArgs](GLHandledArgs 'GLOFC.GLHandledArgs')  
  
  
<a name='GLOFC_GL4_Controls_GLForm_OnClosed()'></a>
***
### GLForm.OnClosed() Method
Called on closed. Override if required in derived classes 
```csharp
public virtual void OnClosed();
```
  
<a name='GLOFC_GL4_Controls_GLForm_OnShown()'></a>
***
### GLForm.OnShown() Method
Called on shown. Override if required in derived classes 
```csharp
public virtual void OnShown();
```
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum'></a>
***
### GLForm.DialogResultEnum Enum
Dialog result when form is a dilaog 
```csharp
public enum GLForm.DialogResultEnum

```
##### Fields
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_Abort'></a>
`Abort` 3  
Abort 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_Cancel'></a>
`Cancel` 2  
Cancel 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_Ignore'></a>
`Ignore` 5  
Ignore 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_No'></a>
`No` 7  
No 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_None'></a>
`None` 0  
No result 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_OK'></a>
`OK` 1  
OK 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_Retry'></a>
`Retry` 4  
Retry 
  
<a name='GLOFC_GL4_Controls_GLForm_DialogResultEnum_Yes'></a>
`Yes` 6  
Yes 
  
  
