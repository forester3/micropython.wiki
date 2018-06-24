# methods:
## init(480, 272)  
initialze of touch panel.  
## get_gesture_id()  
get gesture ID.  
Perhaps, doesn't work. It may work on early F7disco.  
## get_state()  
get touch panel state.  
**touchState** structure is updated from FT5336.  
## point_info(n)  
Return touched point infomation: x, y, weight, event ID, area from touchState.  
n is from 1 to return of touches().  
## reset_touch_data()
reset touch panel state.  
## touches()  
Return the number of touched points from touchState.  
Returning **0** means there is no contact point.  
## deinit()
This is empty function.  