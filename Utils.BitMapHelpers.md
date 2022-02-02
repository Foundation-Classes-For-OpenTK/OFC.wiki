##### [GLOFC](GLOFC-Class-List 'GLOFC-Class-List')
#### [GLOFC.Utils](GLOFC-Class-List#GLOFC_Utils 'GLOFC.Utils')
***
### BitMapHelpers Class
Static Class to help draw bitmaps  
```csharp
public static class BitMapHelpers
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; BitMapHelpers  
***
# Methods
<a name='GLOFC_Utils_BitMapHelpers_ConvertTo(System_Drawing_Bitmap_System_Drawing_Imaging_ImageFormat)'></a>
***
### BitMapHelpers.ConvertTo(Bitmap, ImageFormat) Method
Convert BMP to another format and return the bytes of that format 
```csharp
public static byte[] ConvertTo(this System.Drawing.Bitmap bmp, System.Drawing.Imaging.ImageFormat fmt);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_ConvertTo(System_Drawing_Bitmap_System_Drawing_Imaging_ImageFormat)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_Utils_BitMapHelpers_ConvertTo(System_Drawing_Bitmap_System_Drawing_Imaging_ImageFormat)_fmt'></a>
`fmt` [System.Drawing.Imaging.ImageFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Imaging.ImageFormat 'System.Drawing.Imaging.ImageFormat')  
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_Utils_BitMapHelpers_CreateBitmapFromARGBBytes(int_int_byte__)'></a>
***
### BitMapHelpers.CreateBitmapFromARGBBytes(int, int, byte[]) Method
Create bitmap from ARGB Bytes  
```csharp
public static System.Drawing.Bitmap CreateBitmapFromARGBBytes(int width, int height, byte[] argb);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_CreateBitmapFromARGBBytes(int_int_byte__)_width'></a>
`width` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Width
  
<a name='GLOFC_Utils_BitMapHelpers_CreateBitmapFromARGBBytes(int_int_byte__)_height'></a>
`height` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Height
  
<a name='GLOFC_Utils_BitMapHelpers_CreateBitmapFromARGBBytes(int_int_byte__)_argb'></a>
`argb` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
byte array with ARGB ordered bytes. Stored in order blue,green,red,alpha
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_Utils_BitMapHelpers_Dispose(System_Drawing_Bitmap__)'></a>
***
### BitMapHelpers.Dispose(Bitmap[]) Method
Dispose of an array of bitmaps 
```csharp
public static void Dispose(System.Drawing.Bitmap[] array);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_Dispose(System_Drawing_Bitmap__)_array'></a>
`array` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)'></a>
***
### BitMapHelpers.DrawTextCentreIntoBitmap(Bitmap, string, Font, TextRenderingHint, Color, Nullable&lt;Color&gt;) Method
Draw text centre into a bitmap already defined  
```csharp
public static void DrawTextCentreIntoBitmap(ref System.Drawing.Bitmap bitmap, string text, System.Drawing.Font font, System.Drawing.Text.TextRenderingHint hint, System.Drawing.Color forecolor, System.Nullable<System.Drawing.Color> backcolor=null);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_bitmap'></a>
`bitmap` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap to draw into
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text to draw
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font to draw in
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_hint'></a>
`hint` [System.Drawing.Text.TextRenderingHint](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Text.TextRenderingHint 'System.Drawing.Text.TextRenderingHint')  
Text rendering hint to use
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore colour
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextCentreIntoBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color_)_backcolor'></a>
`backcolor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Back color. If not given, no backcolor is drawn
  
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)'></a>
***
### BitMapHelpers.DrawTextIntoAutoSizedBitmap(string, Size, Font, TextRenderingHint, Color, Color, float, StringFormat) Method
Draw text centre into a autosized bitmap   
```csharp
public static System.Drawing.Bitmap DrawTextIntoAutoSizedBitmap(string text, System.Drawing.Size maxsize, System.Drawing.Font font, System.Drawing.Text.TextRenderingHint hint, System.Drawing.Color forecolor, System.Drawing.Color backcolor, float backscale=1f, System.Drawing.StringFormat textformat=null);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text to draw
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_maxsize'></a>
`maxsize` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Maximum size of bitmap to make
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font to draw in
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_hint'></a>
`hint` [System.Drawing.Text.TextRenderingHint](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Text.TextRenderingHint 'System.Drawing.Text.TextRenderingHint')  
Text rendering hint to use
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore colour
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_backcolor'></a>
`backcolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Back color. If transparent, no back is drawn
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Gradient of back
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoAutoSizedBitmap(string_System_Drawing_Size_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Drawing_Color_float_System_Drawing_StringFormat)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Text format. Setting it allows you to word wrap etc into the bitmap. No format means a single line across the bitmap unless \n is in there 
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)'></a>
***
### BitMapHelpers.DrawTextIntoFixedSizeBitmap(Bitmap, string, Font, TextRenderingHint, Color, Nullable&lt;Color&gt;, float, bool, StringFormat, int) Method
Draw text centre into a bitmap   
```csharp
public static System.Drawing.Bitmap DrawTextIntoFixedSizeBitmap(ref System.Drawing.Bitmap bitmap, string text, System.Drawing.Font font, System.Drawing.Text.TextRenderingHint hint, System.Drawing.Color forecolor, System.Nullable<System.Drawing.Color> backcolor, float backscale=1f, bool centertext=false, System.Drawing.StringFormat textformat=null, int angleback=90);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_bitmap'></a>
`bitmap` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap to draw into
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text to draw
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font to draw in
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_hint'></a>
`hint` [System.Drawing.Text.TextRenderingHint](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Text.TextRenderingHint 'System.Drawing.Text.TextRenderingHint')  
Text rendering hint to use
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore colour
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_backcolor'></a>
`backcolor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Back color. If transparent, no back is drawn
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Gradient of back
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_centertext'></a>
`centertext` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, centre text in box. Ignore textformat
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Text format. Setting it allows you to word wrap etc into the bitmap. No format means a single line across the bitmap unless \n is in there 
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmap(System_Drawing_Bitmap_string_System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int)_angleback'></a>
`angleback` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Angle of gradient on back
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)'></a>
***
### BitMapHelpers.DrawTextIntoFixedSizeBitmaps(Size, string[], Font, TextRenderingHint, Color, Nullable&lt;Color&gt;, float, bool, StringFormat, int, int, int) Method
Draw text centre into a array of automatically made bitmaps  
```csharp
public static System.Drawing.Bitmap[] DrawTextIntoFixedSizeBitmaps(System.Drawing.Size size, string[] text, System.Drawing.Font font, System.Drawing.Text.TextRenderingHint hint, System.Drawing.Color forecolor, System.Nullable<System.Drawing.Color> backcolor, float backscale=1f, bool centertext=false, System.Drawing.StringFormat textformat=null, int angleback=90, int pos=0, int length=-1);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_size'></a>
`size` [System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')  
Size of bitmaps
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array with text to draw
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font to draw in
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_hint'></a>
`hint` [System.Drawing.Text.TextRenderingHint](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Text.TextRenderingHint 'System.Drawing.Text.TextRenderingHint')  
Text rendering hint to use
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_forecolor'></a>
`forecolor` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore colour
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_backcolor'></a>
`backcolor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Back color. If transparent, no back is drawn
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Gradient of back
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_centertext'></a>
`centertext` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, centre text in box. Ignore textformat
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
Text format. Setting it allows you to word wrap etc into the bitmap. No format means a single line across the bitmap unless \n is in there 
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_angleback'></a>
`angleback` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Angle of gradient on back
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_pos'></a>
`pos` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Start position in array to start from
  
<a name='GLOFC_Utils_BitMapHelpers_DrawTextIntoFixedSizeBitmaps(System_Drawing_Size_string___System_Drawing_Font_System_Drawing_Text_TextRenderingHint_System_Drawing_Color_System_Nullable_System_Drawing_Color__float_bool_System_Drawing_StringFormat_int_int_int)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of items to take in array, or -1 means automatically work it out
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='GLOFC_Utils_BitMapHelpers_DumpBitmap(System_Drawing_Bitmap_int)'></a>
***
### BitMapHelpers.DumpBitmap(Bitmap, int) Method
Dump bitmap to debug stream  
```csharp
public static void DumpBitmap(this System.Drawing.Bitmap bmp, int maxy=int.MaxValue);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_DumpBitmap(System_Drawing_Bitmap_int)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_Utils_BitMapHelpers_DumpBitmap(System_Drawing_Bitmap_int)_maxy'></a>
`maxy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum Y to go to
  
  
<a name='GLOFC_Utils_BitMapHelpers_FillBitmap(System_Drawing_Bitmap_System_Drawing_Color_float)'></a>
***
### BitMapHelpers.FillBitmap(Bitmap, Color, float) Method
Fill a bitmap with a colour  
```csharp
public static void FillBitmap(System.Drawing.Bitmap bitmap, System.Drawing.Color color, float backscale=1f);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_FillBitmap(System_Drawing_Bitmap_System_Drawing_Color_float)_bitmap'></a>
`bitmap` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap to fill
  
<a name='GLOFC_Utils_BitMapHelpers_FillBitmap(System_Drawing_Bitmap_System_Drawing_Color_float)_color'></a>
`color` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
Fore colour
  
<a name='GLOFC_Utils_BitMapHelpers_FillBitmap(System_Drawing_Bitmap_System_Drawing_Color_float)_backscale'></a>
`backscale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
Gradient of back
  
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)'></a>
***
### BitMapHelpers.Function(Bitmap, int, int, int, int, BitmapFunction, bool, bool, bool, bool, bool) Method
Perform a function and return info on the bitmap  
```csharp
public static System.Drawing.Bitmap Function(this System.Drawing.Bitmap bmp, int granularityx, int granularityy, int avggranulatityx=0, int avggranulatityy=0, GLOFC.Utils.BitMapHelpers.BitmapFunction mode=GLOFC.Utils.BitMapHelpers.BitmapFunction.Average, bool enablered=true, bool enablegreen=true, bool enableblue=true, bool flipx=false, bool flipy=false);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_granularityx'></a>
`granularityx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
X granularity
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_granularityy'></a>
`granularityy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Y granularity
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_avggranulatityx'></a>
`avggranulatityx` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Average X granularity. If avg granulatity set, you can average over a wider area than the granularity for more smoothing
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_avggranulatityy'></a>
`avggranulatityy` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Average Y granularity
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_mode'></a>
`mode` [BitmapFunction](Utils.BitMapHelpers#GLOFC.Utils.BitMapHelpers.BitmapFunction 'GLOFC.Utils.BitMapHelpers.BitmapFunction')  
Function mode, see enum
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_enablered'></a>
`enablered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Enable red channel
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_enablegreen'></a>
`enablegreen` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Enable green channel
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_enableblue'></a>
`enableblue` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Enable bule channel
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_flipx'></a>
`flipx` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Flip X coord in results
  
<a name='GLOFC_Utils_BitMapHelpers_Function(System_Drawing_Bitmap_int_int_int_int_GLOFC_Utils_BitMapHelpers_BitmapFunction_bool_bool_bool_bool_bool)_flipy'></a>
`flipy` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Flip y coord in results
  
##### Returns
[System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap with results of function
  
<a name='GLOFC_Utils_BitMapHelpers_GetARGBBytes(System_Drawing_Bitmap)'></a>
***
### BitMapHelpers.GetARGBBytes(Bitmap) Method
Get bitmap into byte array  
```csharp
public static byte[] GetARGBBytes(this System.Drawing.Bitmap bmp);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_GetARGBBytes(System_Drawing_Bitmap)_bmp'></a>
`bmp` [System.Drawing.Bitmap](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Bitmap 'System.Drawing.Bitmap')  
Bitmap
  
##### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
byte array with ARGB bytes for each pixel. Stored in order blue,green,red,alpha
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Drawing_StringFormat_System_Nullable_System_Drawing_Size_)'></a>
***
### BitMapHelpers.MeasureStringInBitmap(string, Font, StringFormat, Nullable&lt;Size&gt;) Method
Measure string in bitmap  
```csharp
public static System.Drawing.SizeF MeasureStringInBitmap(string text, System.Drawing.Font font, System.Drawing.StringFormat textformat, System.Nullable<System.Drawing.Size> measurementbox=null);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Drawing_StringFormat_System_Nullable_System_Drawing_Size_)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Drawing_StringFormat_System_Nullable_System_Drawing_Size_)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Drawing_StringFormat_System_Nullable_System_Drawing_Size_)_textformat'></a>
`textformat` [System.Drawing.StringFormat](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.StringFormat 'System.Drawing.StringFormat')  
String format
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Drawing_StringFormat_System_Nullable_System_Drawing_Size_)_measurementbox'></a>
`measurementbox` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
If given, maximum size of text box
  
##### Returns
[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')  
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Nullable_System_Drawing_Size_)'></a>
***
### BitMapHelpers.MeasureStringInBitmap(string, Font, Nullable&lt;Size&gt;) Method
Measure a string using standard string format (Near/NoWrap)  
```csharp
public static System.Drawing.SizeF MeasureStringInBitmap(string text, System.Drawing.Font font, System.Nullable<System.Drawing.Size> measurementbox=null);
```
##### Parameters
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Nullable_System_Drawing_Size_)_text'></a>
`text` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Text
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Nullable_System_Drawing_Size_)_font'></a>
`font` [System.Drawing.Font](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Font 'System.Drawing.Font')  
Font
  
<a name='GLOFC_Utils_BitMapHelpers_MeasureStringInBitmap(string_System_Drawing_Font_System_Nullable_System_Drawing_Size_)_measurementbox'></a>
`measurementbox` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Drawing.Size](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Size 'System.Drawing.Size')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
  
##### Returns
[System.Drawing.SizeF](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.SizeF 'System.Drawing.SizeF')  
  
***
# Enums
<a name='GLOFC_Utils_BitMapHelpers_BitmapFunction'></a>
***
### BitMapHelpers.BitmapFunction Enum
Function select 
```csharp
public enum BitMapHelpers.BitmapFunction

```
##### Fields
<a name='GLOFC_Utils_BitMapHelpers_BitmapFunction_Average'></a>
`Average` 0  
Average bitmap 
  
<a name='GLOFC_Utils_BitMapHelpers_BitmapFunction_HeatMap'></a>
`HeatMap` 1  
Heatmap of bitmap 
  
  
