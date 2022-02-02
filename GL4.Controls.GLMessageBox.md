##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLMessageBox Class
Message box form  
```csharp
public class GLMessageBox
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GLMessageBox  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)'></a>
***
### GLMessageBox.GLMessageBox(string, GLBaseControl, Point, string, string, MessageBoxButtons, Font, Nullable&lt;Color&gt;, Nullable&lt;Color&gt;, Action&lt;GLMessageBox,DialogResultEnum&gt;, bool, bool) Constructor
Construct and display a message box 
```csharp
public GLMessageBox(string name, GLOFC.GL4.Controls.GLBaseControl parent, System.Drawing.Point location, string text, string caption, GLOFC.GL4.Controls.GLMessageBox.MessageBoxButtons buttons=GLOFC.GL4.Controls.GLMessageBox.MessageBoxButtons.OK, System.Drawing.Font font=null, System.Nullable<System.Drawing.Color> backcolor=null, System.Nullable<System.Drawing.Color> forecolor=null, System.Action<GLOFC.GL4.Controls.GLMessageBox,GLOFC.GL4.Controls.GLForm.DialogResultEnum> callback=null, bool moveable=true, bool readonlymarked=true);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Name of message box
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_parent'></a>
`parent` [GLBaseControl](GL4.Controls.GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')  
Who to attach to as parent
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_location'></a>
`location` [System.Drawing.Point](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Point 'System.Drawing.Point')  
Location relative to parent. Set to X=int.MinValue for center
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text for message box
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_caption'></a>
`caption` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Caption for message box 
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_buttons'></a>
`buttons` [MessageBoxButtons](GL4.Controls.GLMessageBox#GLOFC.GL4.Controls.GLMessageBox.MessageBoxButtons 'GLOFC.GL4.Controls.GLMessageBox.MessageBoxButtons')  
What buttons to display (OK is the default)
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
What font to display the text in (null = parent font)
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_backcolor'></a>
`backcolor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Back color of box (null = default)
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_forecolor'></a>
`forecolor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Fore color (null = default)
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_callback'></a>
`callback` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLMessageBox](GLOFC_GL4_Controls_GLMessageBox 'GLOFC.GL4.Controls.GLMessageBox')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[DialogResultEnum](GLOFC_GL4_Controls_GLForm#GLOFC_GL4_Controls_GLForm_DialogResultEnum 'GLOFC.GL4.Controls.GLForm.DialogResultEnum')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
Callback function, called when user has made a selection or hit close (result Cancel). May be null
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_moveable'></a>
`moveable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if dialog should be moveable
  
<a name='GLOFC_GL4_Controls_GLMessageBox_GLMessageBox(string_GLOFC_GL4_Controls_GLBaseControl_System_Drawing_Point_string_string_GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_System_Drawing_Font_System_Nullable_System_Drawing_Color__System_Nullable_System_Drawing_Color__System_Action_GLOFC_GL4_Controls_GLMessageBox_GLOFC_GL4_Controls_GLForm_DialogResultEnum__bool_bool)_readonlymarked'></a>
`readonlymarked` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Indicate if text is editable
  
  
***
# Enums
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons'></a>
***
### GLMessageBox.MessageBoxButtons Enum
Message box type 
```csharp
public enum GLMessageBox.MessageBoxButtons

```
##### Fields
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_AbortRetryIgnore'></a>
`AbortRetryIgnore` 2  
Abort, Retry and Ignore
  
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_OK'></a>
`OK` 0  
OK only
  
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_OKCancel'></a>
`OKCancel` 1  
OK and Cancel
  
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_RetryCancel'></a>
`RetryCancel` 5  
Retry or Cancel
  
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_YesNo'></a>
`YesNo` 4  
Yes or No
  
<a name='GLOFC_GL4_Controls_GLMessageBox_MessageBoxButtons_YesNoCancel'></a>
`YesNoCancel` 3  
Yes, No and Cancel 
  
  
