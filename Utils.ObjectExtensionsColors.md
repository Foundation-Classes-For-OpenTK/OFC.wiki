##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Utils](GLOFC-Class-List#GLOFC_Utils 'GLOFC.Utils')
***
### ObjectExtensionsColors Class
Static extensions for helping with Color  
```csharp
public static class ObjectExtensionsColors
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ObjectExtensionsColors  
***
# Methods
<a name='GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)'></a>
***
### ObjectExtensionsColors.Average(Color, Color, float) Method
Average two [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') objects together, complete with alpha, with [ratio](GLOFC_Utils_ObjectExtensionsColors#GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)_ratio 'GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color, System.Drawing.Color, float).ratio')  
determining the ratio of the original color to the [other](Utils.ObjectExtensionsColors#GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color.System.Drawing.Color.float).other 'GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color, System.Drawing.Color, float).other')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color').  
```csharp
public static System.Drawing.Color Average(this System.Drawing.Color c, System.Drawing.Color other, float ratio=0.5f);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
The color.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)_other'></a>
`other` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
The [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') to average with this one.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)_ratio'></a>
`ratio` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
(0.0f-1.0f) The strength of the original [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') in the resulting value. 1.0f means  
            all original, while 0.0f means all [other](Utils.ObjectExtensionsColors#GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color.System.Drawing.Color.float).other 'GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color, System.Drawing.Color, float).other'), with 0.5f being an equal mix between the two.
  
##### Returns
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
The average of the two [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')s given the ratio specified by [ratio](GLOFC_Utils_ObjectExtensionsColors#GLOFC_Utils_ObjectExtensionsColors_Average(System_Drawing_Color_System_Drawing_Color_float)_ratio 'GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color, System.Drawing.Color, float).ratio').
##### Exceptions
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
If [ratio](Utils.ObjectExtensionsColors#GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color.System.Drawing.Color.float).ratio 'GLOFC.Utils.ObjectExtensionsColors.Average(System.Drawing.Color, System.Drawing.Color, float).ratio') is NaN.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_InvertBrightness(System_Drawing_Color_float)'></a>
***
### ObjectExtensionsColors.InvertBrightness(Color, float) Method
Invert the brightness of a colour  
```csharp
public static System.Drawing.Color InvertBrightness(this System.Drawing.Color c, float amount=0.5f);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_InvertBrightness(System_Drawing_Color_float)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_InvertBrightness(System_Drawing_Color_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_IsEqual(System_Drawing_Color_System_Drawing_Color)'></a>
***
### ObjectExtensionsColors.IsEqual(Color, Color) Method
Determine if two colors are both fully transparent or are otherwise equal in value, ignoring  
any stupid naming comparisons or RGB comparisons when both are fully transparent.  
```csharp
public static bool IsEqual(this System.Drawing.Color c, System.Drawing.Color other);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_IsEqual(System_Drawing_Color_System_Drawing_Color)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_IsEqual(System_Drawing_Color_System_Drawing_Color)_other'></a>
`other` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
`true` if the colors are both fully transparent or are equal in value; `false` otherwise.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_IsFullyTransparent(System_Drawing_Color)'></a>
***
### ObjectExtensionsColors.IsFullyTransparent(Color) Method
Determine whether or not a [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') is completely transparent.  
```csharp
public static bool IsFullyTransparent(this System.Drawing.Color c);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_IsFullyTransparent(System_Drawing_Color)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
`true` if the [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') is completely transparent; `false` otherwise.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_IsSemiTransparent(System_Drawing_Color)'></a>
***
### ObjectExtensionsColors.IsSemiTransparent(Color) Method
Determine whether or not a [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') contains an alpha component.  
```csharp
public static bool IsSemiTransparent(this System.Drawing.Color c);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_IsSemiTransparent(System_Drawing_Color)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
##### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
`true` if the color is at least partially transparent; `false` if it is fully opaque.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_Multiply(System_Drawing_Color_float)'></a>
***
### ObjectExtensionsColors.Multiply(Color, float) Method
Multiply a color. That is, brighten or darken all three channels by the same [amount](Utils.ObjectExtensionsColors#GLOFC.Utils.ObjectExtensionsColors.Multiply(System.Drawing.Color.float).amount 'GLOFC.Utils.ObjectExtensionsColors.Multiply(System.Drawing.Color, float).amount'), without modification to the alpha channel.  
```csharp
public static System.Drawing.Color Multiply(this System.Drawing.Color c, float amount=1f);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_Multiply(System_Drawing_Color_float)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
The color.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_Multiply(System_Drawing_Color_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
`1.0` will yield an identical color, `0.0` will yield black, `0.5` will  
            be half as bright, `2.0` will be twice as bright. Negative values will be treated as positive.
  
##### Returns
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
The multiplied color with the new brightness. If [amount](Utils.ObjectExtensionsColors#GLOFC.Utils.ObjectExtensionsColors.Multiply(System.Drawing.Color.float).amount 'GLOFC.Utils.ObjectExtensionsColors.Multiply(System.Drawing.Color, float).amount') is  
            `float.NaN`, the value returned will be unchanged.
#### Remarks
Any components with a zero value (such as Black) will always return a zero value component.
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)'></a>
***
### ObjectExtensionsColors.MultiplyAdd(Color, float, float, float, float, float, float) Method
Multiply and add to colour   
```csharp
public static System.Drawing.Color MultiplyAdd(this System.Drawing.Color c, float redamount=1f, float greenamount=1f, float blueamount=1f, float redoffset=0f, float greenoffset=0f, float blueoffset=0f);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_redamount'></a>
`redamount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_greenamount'></a>
`greenamount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_blueamount'></a>
`blueamount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_redoffset'></a>
`redoffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_greenoffset'></a>
`greenoffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyAdd(System_Drawing_Color_float_float_float_float_float_float)_blueoffset'></a>
`blueoffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyBrightness(System_Drawing_Color_float)'></a>
***
### ObjectExtensionsColors.MultiplyBrightness(Color, float) Method
Increase of decrease the brightess of a colour   
```csharp
public static System.Drawing.Color MultiplyBrightness(this System.Drawing.Color c, float amount=1f);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyBrightness(System_Drawing_Color_float)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_MultiplyBrightness(System_Drawing_Color_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
##### Returns
[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
<a name='GLOFC_Utils_ObjectExtensionsColors_PackRGB(System_Drawing_Color)'></a>
***
### ObjectExtensionsColors.PackRGB(Color) Method
Pack an colour into an Int. No Alpha  
```csharp
public static int PackRGB(this System.Drawing.Color c);
```
##### Parameters
<a name='GLOFC_Utils_ObjectExtensionsColors_PackRGB(System_Drawing_Color)_c'></a>
`c` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
  
##### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
