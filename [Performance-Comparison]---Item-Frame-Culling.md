Here we will be showing off the item frame culling, and comparing it against vanilla & sodium.  

## 3 Face Culling
3-face culling is a system I use to only render 3-sides of an item in item frames. This is only active when items in an item frame are not rotated on a 45-degree angle.  
**W.I.P.** - Explain how it works

These test comparisons are using 7350 invisible item frames with a stone block in them.

**Vanilla:** ~35 fps  
<a href="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/vanilla-0.4.0.png"><img alt="Vanilla" src="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/vanilla-0.4.0.png?raw=true" width="50%"></a>   

**Sodium:** ~45 fps  
<a href="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/sodium-0.4.0.png"><img alt="Sodium" src="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/sodium-0.4.0.png?raw=true" width="50%"></a>  

**MoreCulling:** ~45 fps  
<a href="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/moreculling-0.4.0.png"><img alt="MoreCulling" src="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/moreculling-0.4.0.png?raw=true" width="50%"></a>  

**Sodium + MoreCulling:** ~55 fps  
<a href="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/sodium+moreculling-0.4.0.png"><img alt="Sodium and MoreCulling" src="https://github.com/fxmorin/MoreCulling/blob/master/images/ItemFrameCulling/sodium+moreculling-0.4.0.png?raw=true" width="50%"></a>  

As you can see, MoreCulling drastically improves vanilla and sodium

## General Item Frame Culling
Here I will talk about culling the back of item frames. **W.I.P.**