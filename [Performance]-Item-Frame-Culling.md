On this page, we will compare vanilla, sodium, and MoreCulling. To show how much MoreCulling can help with performance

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

As you can see, MoreCulling drastically improves vanilla and sodium when it comes to item frame rendering for blocks (and soon items) using 3-face culling

## Back Culling
Back culling does as it says, it removes the back of items in item frames if it's impossible for you to see the back of the item frame.  
This has a large impact since items in item frames consist of many boxes, each with 6 sides. Some items have 32+ of these boxes. So culling them saves you 32 render calls per item frame, this is much more visible when the items are enchanted since these calls are more expensive!
  
**W.I.P** - Add images  