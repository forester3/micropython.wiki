# forester3/micropython wiki!  
**My branch names are:**  
stm32-ethrenet-F7DISC  
f7disc-lcd  

## branch: f7disc-lcd  

lcdF7D and tchF7D module contain BSP driver.  
BSP driver has some probrem, so you try to use carefully this module.

### Latest in this branch

**lcdF7D** module feature can be found here: https://github.com/forester3/micropython/wiki/lcdF7D  
Update ** clear(), set_text_color(), set_back_color()** and **draw_pixel()** methods  
Add **scroll**(dx,dy) methods likes framebuf.scroll in lcdF7D module.

### Second tag name is **v0.4.0-f7dlcd**.  
New touch panel module is added, it is named **tchF7D**.  
**tchF7D** module feature can be found here:https://github.com/forester3/micropython/wiki/tchF7D

#### First tag name is **v0.3.0-lcdF7D**.  
LCD module is named **lcdF7D**  
It is first LCD module using upstream/master tag v1.9.4.  
The reference of the ported BSP driver can be found here:
https://os.mbed.com/teams/ST/code/BSP_DISCO_F746NG/docs/tip/stm32746g__discovery__lcd_8c.html  
The lcd module contains every function call the above except static and weak funtions.  
And uint32_t ARGB argument is split, you prepare separate arguments for A, R, G and B.  
## branch: stm32-ethrenet-F7DISC  
At first, please read [README.md](https://github.com/forester3/micropython/blob/stm32-ethernet-F7DISC/README.md) in this branch.  
This branch is based on boochow's [stm32-ethernet](https://github.com/boochow/micropython/tree/stm32-ethernet) branch.  
Latest update for RMII ethernet function is in https://github.com/micropython/micropython/pull/3808  