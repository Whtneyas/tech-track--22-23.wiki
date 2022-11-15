###   Scroll snap 
 

### Scroll control

### Overflow 


*  **Root scroller**

   Top most scroller. It is just a html tag you don't have to do a 
   nything.

* **Implicit scroller**

    Any scroller that are nested or scrollers that are not the 
    roots scroller 

* **Scroll port**

   The viewport frame of a scroller
 
    /* for the scrollport */

   `scroll-snap-type: x proximity` - Tells the scroller to snap 
    if  the user is close;

    `scroll-snap-type: y mandatory` - The scroll must find a snap 
     point 

    /* for scroll items */

    `scroll-snap-align: start;`

    `scroll-snap-align: center;`- Every child in the parent will 
     be scrolled to the center 

    `scroll-snap-align: end;`

    `scroll-snap-stop: Tells the browser when to stop when the 
      user stop scrolling 
    

* **Scroll axis**   

    A 2d coordinate system to translate along. 

* **Scroll Behavior**   

   From css or js. Control if browser scroll should be instant 
    or animated

* **Overscroll Behavior**    

   Should a nested scroller trap its interia or not . Example 
   when you want to scroll you nexted scroll and the background 
   images start moving with it. With behavior control you can 
    avoid this issue 

* **Overscroll Effect** 

   UI feedback informing users they've reached their limit to 
    scroll. 

* **Scroll hint** 

    Tell the user taht there is space to flow 

### Scroll snap - The basics 

* **Matrix**
 Both axis - scrolls horizontally and vertically
<img width="898" alt="image" src="https://user-images.githubusercontent.com/90154152/201958839-a4174f3f-9673-4f51-9209-71eb6ebee4f9.png">




**Single snap**
  
<img width="854" alt="image" src="https://user-images.githubusercontent.com/90154152/201959095-a0ed9381-4587-498e-9928-e0b5759dd4d1.png">

**Trapping scroll**

The conatained scrolls within the specified range and the default scrolls with the background. 

<img width="788" alt="image" src="https://user-images.githubusercontent.com/90154152/201960566-db0601e9-b743-4865-a789-3ad699eb5569.png">

**Scroll padding**

Without padding the elements touches the scroll point while scrollling  and with padding it makes sure to stay away from scroll point edge; 

<img width="818" alt="image" src="https://user-images.githubusercontent.com/90154152/201963039-0e548da1-f5ba-4abf-9a2b-7f1839ef4cdd.png">


**Scroll margin**

 Snapping away from the edging using margin 

<img width="824" alt="image" src="https://user-images.githubusercontent.com/90154152/201965884-19f04344-4399-42a9-a457-479e2c4972c6.png">

**Scroll into view**

 Scroll item into view smoothing. How you want it to be into view.  

<img width="875" alt="image" src="https://user-images.githubusercontent.com/90154152/201966704-9697400e-6824-400d-bb8e-4fb470843329.png">


**Snap After layout**
 
You can change the size of the scroll port in the snap child stating view  













  
    
   

 