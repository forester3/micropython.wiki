# LCD module is named **lcdF7D**  

The reference of the ported BSP driver can be found here:
https://os.mbed.com/teams/ST/code/BSP_DISCO_F746NG/docs/tip/stm32746g__discovery__lcd_8c.html  
The lcd module contains every function call the above except static and weak funtions.  
And uint32_t ARGB argument is split, you prepare separate arguments for A, R, G and B.  

## Updated  
The **clear(), set_text_color()** and **set_back_color()** method has supported variable arguments.  

1 Argument sets RGB 24-bit color. Alpha is fixed at **255**.  
2 Arguments set Alpha and RGB24 bit color.  
3 Arguments set **8-bit** color of R, G, B. Alpha is fixed at **255**.  
4 Arguments set A, R, G, B 8-bit color.  

The **draw_pixel()** method is analogous to the above.  

## Methods:  
Method different from that of the BSP driver is following.  

---
### clear( [color 4args max] )  
If color args is not set, back color is used.  
If 1 to 4 color arguments are set, see draw_pixel().  

---
### draw_pixel( x, y, [color 4args max])  
x and y args is is pixel position. The minimum number of arguments is **two**.  
If color args is not set, text color is used.  
If one color arg is given, the argument means RGB 24bit, and alpha is fixed at 255.  
If two color args are given, 1st arg is alpha with 8bit, and 2nd is RGB 24bit.  
If three color args are given, three args are used R, G and B each 8bit color. Alpha is fixed at 255.  
If four color args are given, the args are used A, R, G and B each 8bit color.  

---
### font_height()  
Return the height of font in pixels. It is same to line height.

---
### font_width()
Return the width of font in pixels.  

---
### scroll( dx, dy )
Shift the contents of the LCD buffer by the given vector.  
The Previous display will remain at the opposite end of vector direction.  

---
### set_text_color( color 1arg min to 4args max )
set text color.  
About color arguments, see draw_pixel()  

---
### set_back_color( color 1arg min to 4args max )
set background color.  
About color arguments, see draw_pixel()  
