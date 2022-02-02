##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLMultiLineTextBox Class
Multi line text box control  
```csharp
public class GLMultiLineTextBox : GLOFC.GL4.Controls.GLForeDisplayTextBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') &#129106; GLMultiLineTextBox  

Derived  
&#8627; [GLTextBox](GL4.Controls.GLTextBox 'GLOFC.GL4.Controls.GLTextBox')  
&#8627; [GLTextBoxAutoComplete](GL4.Controls.GLTextBoxAutoComplete 'GLOFC.GL4.Controls.GLTextBoxAutoComplete')  
***
# Constructors
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_GLMultiLineTextBox()'></a>
***
### GLMultiLineTextBox.GLMultiLineTextBox() Constructor
Default Constructor 
```csharp
public GLMultiLineTextBox();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_GLMultiLineTextBox(string_System_Drawing_Rectangle_string)'></a>
***
### GLMultiLineTextBox.GLMultiLineTextBox(string, Rectangle, string) Constructor
Construct with name, bounds and text contents 
```csharp
public GLMultiLineTextBox(string name, System.Drawing.Rectangle pos, string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_GLMultiLineTextBox(string_System_Drawing_Rectangle_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_GLMultiLineTextBox(string_System_Drawing_Rectangle_string)_pos'></a>
`pos` [System.Drawing.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Rectangle 'System.Drawing.Rectangle')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_GLMultiLineTextBox(string_System_Drawing_Rectangle_string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_AllowControlChars'></a>
***
### GLMultiLineTextBox.AllowControlChars Property
Allow control character in text 
```csharp
public bool AllowControlChars { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_AutoSize'></a>
***
### GLMultiLineTextBox.AutoSize Property
Disable autosize, not supported. See CalculateTextArea for a method for external auto sizing 
```csharp
public bool AutoSize { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_BackErrorColor'></a>
***
### GLMultiLineTextBox.BackErrorColor Property
Error back color
```csharp
public System.Drawing.Color BackErrorColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_ClearOnFirstChar'></a>
***
### GLMultiLineTextBox.ClearOnFirstChar Property
Set true so when first character is types the text box is cleared 
```csharp
public bool ClearOnFirstChar { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CRLF'></a>
***
### GLMultiLineTextBox.CRLF Property
Set to determine CRLF or LF is used
```csharp
public bool CRLF { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_EnableHorizontalScrollBar'></a>
***
### GLMultiLineTextBox.EnableHorizontalScrollBar Property
Enable horizontal scroll bar 
```csharp
public bool EnableHorizontalScrollBar { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_EnableVerticalScrollBar'></a>
***
### GLMultiLineTextBox.EnableVerticalScrollBar Property
Enable vertical scroll bar
```csharp
public bool EnableVerticalScrollBar { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_FirstDisplayedCharacter'></a>
***
### GLMultiLineTextBox.FirstDisplayedCharacter Property
First displayed character index 
```csharp
public int FirstDisplayedCharacter { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_FirstDisplayedLine'></a>
***
### GLMultiLineTextBox.FirstDisplayedLine Property
First displayed line on screen (0 onwards)
```csharp
public int FirstDisplayedLine { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_FlashingCursor'></a>
***
### GLMultiLineTextBox.FlashingCursor Property
Set to enable a flashing cursor 
```csharp
public bool FlashingCursor { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_HighlightColor'></a>
***
### GLMultiLineTextBox.HighlightColor Property
Highlight back color for selection 
```csharp
public System.Drawing.Color HighlightColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InErrorCondition'></a>
***
### GLMultiLineTextBox.InErrorCondition Property
Error condition enable or disable 
```csharp
public bool InErrorCondition { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Insert'></a>
***
### GLMultiLineTextBox.Insert Property
Insert mode 
```csharp
public bool Insert { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_IsSelectionActive'></a>
***
### GLMultiLineTextBox.IsSelectionActive Property
Is selection active 
```csharp
public bool IsSelectionActive { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_LineColor'></a>
***
### GLMultiLineTextBox.LineColor Property
Line separator color, default is line separator is off (Color.Transparent) 
```csharp
public System.Drawing.Color LineColor { get; set; }
```
##### Property Value
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_LineHeight'></a>
***
### GLMultiLineTextBox.LineHeight Property
Height of lines. Note changing Font changes this
```csharp
public int LineHeight { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_MaxLineLength'></a>
***
### GLMultiLineTextBox.MaxLineLength Property
Maximum line length found (not including line termination characters)
```csharp
public int MaxLineLength { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_MultiLineMode'></a>
***
### GLMultiLineTextBox.MultiLineMode Property
Set true to enable multiline text box.   
           Set false for a single line text box, in which case TextAlign then determines alignment in box (vert only)  
           Do this before control becomes active.  
           
```csharp
public bool MultiLineMode { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_NumberOfLines'></a>
***
### GLMultiLineTextBox.NumberOfLines Property
Number of lines in text
```csharp
public int NumberOfLines { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_ReadOnly'></a>
***
### GLMultiLineTextBox.ReadOnly Property
Set to make read only. No user editing is allowed, and editing commands will not work 
```csharp
public bool ReadOnly { get; set; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_ReturnPressed'></a>
***
### GLMultiLineTextBox.ReturnPressed Property
Callback when return pressed, and only if MultiLineMode = false. Not fired programatically when changing Text 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> ReturnPressed { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_RightClickMenuFont'></a>
***
### GLMultiLineTextBox.RightClickMenuFont Property
Font for right click menu. If null, use Font for this control 
```csharp
public System.Drawing.Font RightClickMenuFont { get; set; }
```
##### Property Value
[System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_ScrollBarWidth'></a>
***
### GLMultiLineTextBox.ScrollBarWidth Property
Scroll bar width 
```csharp
public int ScrollBarWidth { get; set; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SelectedText'></a>
***
### GLMultiLineTextBox.SelectedText Property
Return the selected text, including any LF/CR characters within it. Null if no text is selected
```csharp
public string SelectedText { get; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SelectionEnd'></a>
***
### GLMultiLineTextBox.SelectionEnd Property
Selection end index 
```csharp
public int SelectionEnd { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SelectionStart'></a>
***
### GLMultiLineTextBox.SelectionStart Property
Selection start index 
```csharp
public int SelectionStart { get; }
```
##### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_TextBoundary'></a>
***
### GLMultiLineTextBox.TextBoundary Property
Controls where text is painted within control 
```csharp
public GLOFC.GL4.Controls.GLBaseControl.MarginType TextBoundary { get; set; }
```
##### Property Value
[MarginType](GL4.Controls.GLBaseControl#GLOFC.GL4.Controls.GLBaseControl.MarginType 'GLOFC.GL4.Controls.GLBaseControl.MarginType')
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_TextChanged'></a>
***
### GLMultiLineTextBox.TextChanged Property
Callback when text changed. Not fired programatically when changing Text 
```csharp
public System.Action<GLOFC.GL4.Controls.GLBaseControl> TextChanged { get; set; }
```
##### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Backspace()'></a>
***
### GLMultiLineTextBox.Backspace() Method
Delete the character to the left, or delete the selection.  
           
```csharp
public void Backspace();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CalculateTextArea(System_Drawing_Size_System_Drawing_Size)'></a>
***
### GLMultiLineTextBox.CalculateTextArea(Size, Size) Method
Estimate size of bitmap needed for this text  
This needs the font set up and TextBoundary  
```csharp
public System.Tuple<System.Drawing.Size,bool> CalculateTextArea(System.Drawing.Size min, System.Drawing.Size max);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CalculateTextArea(System_Drawing_Size_System_Drawing_Size)_min'></a>
`min` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Minimum size of box
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CalculateTextArea(System_Drawing_Size_System_Drawing_Size)_max'></a>
`max` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Maximum size of box
  
##### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
Tuple with estimated width and height, and indicate if horizonal scroll needed
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Clear()'></a>
***
### GLMultiLineTextBox.Clear() Method
Clear all text
```csharp
public void Clear();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_ClearSelection()'></a>
***
### GLMultiLineTextBox.ClearSelection() Method
Clear the selection 
```csharp
public void ClearSelection();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Copy()'></a>
***
### GLMultiLineTextBox.Copy() Method
Copy selected text to clipboard. True if copied to clipboard 
```csharp
public bool Copy();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorDown(bool_int)'></a>
***
### GLMultiLineTextBox.CursorDown(bool, int) Method
Cursor move down, by count. If clearselection is true, selection is cleared 
```csharp
public void CursorDown(bool clearselection=false, int count=1);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorDown(bool_int)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorDown(bool_int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorLeft(bool_int)'></a>
***
### GLMultiLineTextBox.CursorLeft(bool, int) Method
Cursor move left, by count, back up over lines if required. If clearselection is true, selection is cleared 
```csharp
public void CursorLeft(bool clearselection=false, int count=1);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorLeft(bool_int)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorLeft(bool_int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorRight(bool_int)'></a>
***
### GLMultiLineTextBox.CursorRight(bool, int) Method
Cursor move right, by count, over line ends. If clearselection is true, selection is cleared 
```csharp
public void CursorRight(bool clearselection=false, int count=1);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorRight(bool_int)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorRight(bool_int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorToEnd()'></a>
***
### GLMultiLineTextBox.CursorToEnd() Method
Cursor to end of text 
```csharp
public void CursorToEnd();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorToTop()'></a>
***
### GLMultiLineTextBox.CursorToTop() Method
Cursor to start of text 
```csharp
public void CursorToTop();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorUp(bool_int)'></a>
***
### GLMultiLineTextBox.CursorUp(bool, int) Method
Cursor move up, by count. If clearselection is true, selection is cleared 
```csharp
public void CursorUp(bool clearselection=false, int count=1);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorUp(bool_int)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_CursorUp(bool_int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Cut()'></a>
***
### GLMultiLineTextBox.Cut() Method
Cut selected text to clipboard. True if copied to clipboard 
```csharp
public bool Cut();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Delete()'></a>
***
### GLMultiLineTextBox.Delete() Method
Delete the character to the right, or delete the selection.  
           
```csharp
public void Delete();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_DeleteSelection()'></a>
***
### GLMultiLineTextBox.DeleteSelection() Method
Delete the selection. Return true if selection was present 
```csharp
public bool DeleteSelection();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_End(bool)'></a>
***
### GLMultiLineTextBox.End(bool) Method
Cursor move to end position (End of line). If clearselection is true, selection is cleared 
```csharp
public void End(bool clearselection=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_End(bool)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Home(bool)'></a>
***
### GLMultiLineTextBox.Home(bool) Method
Cursor move to home position (Start of line). If clearselection is true, selection is cleared 
```csharp
public void Home(bool clearselection=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Home(bool)_clearselection'></a>
`clearselection` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertCRLF()'></a>
***
### GLMultiLineTextBox.InsertCRLF() Method
Insert a line break (CR+LF or LF dependent on CRLF state) at cursor position.   
           Any current selection is removed.  
           
```csharp
public void InsertCRLF();
```
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertText(string_bool)'></a>
***
### GLMultiLineTextBox.InsertText(string, bool) Method
Insert text at cursor position. No CR/LF is allowed in text.  
           Any current selection is removed.  
           
```csharp
public void InsertText(string text, bool insertinplace=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertText(string_bool)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertText(string_bool)_insertinplace'></a>
`insertinplace` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertTextWithCRLF(string_bool)'></a>
***
### GLMultiLineTextBox.InsertTextWithCRLF(string, bool) Method
Insert text at cursor position, with LF/CR or LF or CR allowed in text.  
           Any current selection is removed.  
           Note the type of end of line inserted is determined by the CRLF state, not by the form in the text  
           
```csharp
public void InsertTextWithCRLF(string text, bool insertinplace=false);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertTextWithCRLF(string_bool)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_InsertTextWithCRLF(string_bool)_insertinplace'></a>
`insertinplace` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_OverwriteText(string)'></a>
***
### GLMultiLineTextBox.OverwriteText(string) Method
Overwrite text at cursor position. No CR/LF is allowed in text.  
           Any current selection is removed.  
           
```csharp
public void OverwriteText(string text);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_OverwriteText(string)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_Paste()'></a>
***
### GLMultiLineTextBox.Paste() Method
Paste the clipboard text to the cursor position. True if pasted 
```csharp
public bool Paste();
```
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SetCursorPos(int)'></a>
***
### GLMultiLineTextBox.SetCursorPos(int) Method
Set cursor position to this index 
```csharp
public void SetCursorPos(int p);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SetCursorPos(int)_p'></a>
`p` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SetSelection(int_int)'></a>
***
### GLMultiLineTextBox.SetSelection(int, int) Method
Set the selection area to these values.  If start=end selection is cancelled 
```csharp
public void SetSelection(int start, int end);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SetSelection(int_int)_start'></a>
`start` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='GLOFC_GL4_Controls_GLMultiLineTextBox_SetSelection(int_int)_end'></a>
`end` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
