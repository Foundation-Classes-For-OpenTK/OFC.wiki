##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.GL4.Controls](GLOFC-Class-List#GLOFC_GL4_Controls 'GLOFC.GL4.Controls')
***
### GLNumberBox&lt;T&gt; Class
Text box for numbers control  
```csharp
public abstract class GLNumberBox<T> : GLOFC.GL4.Controls.GLTextBox
```
##### Type parameters
<a name='GLOFC_GL4_Controls_GLNumberBox_T__T'></a>
`T`  
Type of number
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl') &#129106; [GLForeDisplayBase](GLOFC_GL4_Controls_GLForeDisplayBase 'GLOFC.GL4.Controls.GLForeDisplayBase') &#129106; [GLForeDisplayTextBase](GLOFC_GL4_Controls_GLForeDisplayTextBase 'GLOFC.GL4.Controls.GLForeDisplayTextBase') &#129106; [GLMultiLineTextBox](GLOFC_GL4_Controls_GLMultiLineTextBox 'GLOFC.GL4.Controls.GLMultiLineTextBox') &#129106; [GLTextBox](GLOFC_GL4_Controls_GLTextBox 'GLOFC.GL4.Controls.GLTextBox') &#129106; GLNumberBox&lt;T&gt;  

Derived  
&#8627; [GLNumberBoxDouble](GL4.Controls.GLNumberBoxDouble 'GLOFC.GL4.Controls.GLNumberBoxDouble')  
&#8627; [GLNumberBoxFloat](GL4.Controls.GLNumberBoxFloat 'GLOFC.GL4.Controls.GLNumberBoxFloat')  
&#8627; [GLNumberBoxLong](GL4.Controls.GLNumberBoxLong 'GLOFC.GL4.Controls.GLNumberBoxLong')  
***
# Fields
<a name='GLOFC_GL4_Controls_GLNumberBox_T__ValidityChanged'></a>
***
### GLNumberBox&lt;T&gt;.ValidityChanged Field
Callback when validity of number changes. bool indicates if valid.
```csharp
public Action<GLBaseControl,bool> ValidityChanged;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__ValueChanged'></a>
***
### GLNumberBox&lt;T&gt;.ValueChanged Field
Callback when value changes 
```csharp
public Action<GLBaseControl> ValueChanged;
```
##### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[GLBaseControl](GLOFC_GL4_Controls_GLBaseControl 'GLOFC.GL4.Controls.GLBaseControl')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
***
# Properties
<a name='GLOFC_GL4_Controls_GLNumberBox_T__Format'></a>
***
### GLNumberBox&lt;T&gt;.Format Property
Set the format to print the number in   
           See <href>https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings</href>
```csharp
public string Format { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__FormatCulture'></a>
***
### GLNumberBox&lt;T&gt;.FormatCulture Property
Set the format culture to use. Default is CurrentCulture 
```csharp
public System.Globalization.CultureInfo FormatCulture { get; set; }
```
##### Property Value
[System.Globalization.CultureInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Globalization.CultureInfo 'System.Globalization.CultureInfo')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__IsValid'></a>
***
### GLNumberBox&lt;T&gt;.IsValid Property
Is the current text in box valid? 
```csharp
public bool IsValid { get; }
```
##### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__Maximum'></a>
***
### GLNumberBox&lt;T&gt;.Maximum Property
Maximum value to allow. If outside, InErrorCondition will be set 
```csharp
public T Maximum { get; set; }
```
##### Property Value
[T](GL4.Controls.GLNumberBox.T.#GLOFC.GL4.Controls.GLNumberBox.T..T 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;.T')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__Minimum'></a>
***
### GLNumberBox&lt;T&gt;.Minimum Property
Minimum value to allow. If outside, InErrorCondition will be set 
```csharp
public T Minimum { get; set; }
```
##### Property Value
[T](GL4.Controls.GLNumberBox.T.#GLOFC.GL4.Controls.GLNumberBox.T..T 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;.T')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__Text'></a>
***
### GLNumberBox&lt;T&gt;.Text Property
Get Text only. No set 
```csharp
public string Text { get; set; }
```
##### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__Value'></a>
***
### GLNumberBox&lt;T&gt;.Value Property
Get value of box (which is the last valid value) or set the value and the text box. No events are fired on set.
```csharp
public T Value { get; set; }
```
##### Property Value
[T](GL4.Controls.GLNumberBox.T.#GLOFC.GL4.Controls.GLNumberBox.T..T 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;.T')
  
***
# Methods
<a name='GLOFC_GL4_Controls_GLNumberBox_T__SetBlank()'></a>
***
### GLNumberBox&lt;T&gt;.SetBlank() Method
Set the control blank but without an error 
```csharp
public void SetBlank();
```
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__SetComparitor(GLOFC_GL4_Controls_GLNumberBox_T__int)'></a>
***
### GLNumberBox&lt;T&gt;.SetComparitor(GLNumberBox&lt;T&gt;, int) Method
Compare this number box against another, and set the compare mode: -2 (less than -1(less) 0 (equal) 1 (greater) 2 (greater than) 
```csharp
public void SetComparitor(GLOFC.GL4.Controls.GLNumberBox<T> other, int compare);
```
##### Parameters
<a name='GLOFC_GL4_Controls_GLNumberBox_T__SetComparitor(GLOFC_GL4_Controls_GLNumberBox_T__int)_other'></a>
`other` [GLOFC.GL4.Controls.GLNumberBox&lt;](GL4.Controls.GLNumberBox.T. 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;')[T](GLOFC_GL4_Controls_GLNumberBox_T_#GLOFC_GL4_Controls_GLNumberBox_T__T 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;.T')[&gt;](GLOFC_GL4_Controls_GLNumberBox_T_ 'GLOFC.GL4.Controls.GLNumberBox&lt;T&gt;')  
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__SetComparitor(GLOFC_GL4_Controls_GLNumberBox_T__int)_compare'></a>
`compare` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
  
<a name='GLOFC_GL4_Controls_GLNumberBox_T__SetNonBlank()'></a>
***
### GLNumberBox&lt;T&gt;.SetNonBlank() Method
Set the control to the last valid value (given by Value)
```csharp
public void SetNonBlank();
```
  
