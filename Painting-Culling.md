On this page, we will compare vanilla, sodium, and MoreCulling.  
This optimization is not very large, however it can help when a lot of paintings are being used.  

We cull the back, and the inner walls of paintings.  

## Comparing Performance
These test comparisons are using 330 paintings of various sizes.  

**Vanilla:** ~390 fps  
<a href="https://github.com/user-attachments/assets/65e60aca-ef79-40e3-b6ca-0b94005da95d"><img alt="Vanilla" src="https://github.com/user-attachments/assets/65e60aca-ef79-40e3-b6ca-0b94005da95d" width="50%"></a>   

**Sodium:** ~405 fps  
<a href="https://github.com/user-attachments/assets/44fa1cca-ec54-4220-b1fa-f24095e9b68e"><img alt="Sodium" src="https://github.com/user-attachments/assets/44fa1cca-ec54-4220-b1fa-f24095e9b68e" width="50%"></a>  

**MoreCulling:** ~460 fps  
<a href="https://github.com/user-attachments/assets/268f84e4-839c-4473-8877-ffa1d1921ed4"><img alt="MoreCulling" src="https://github.com/user-attachments/assets/268f84e4-839c-4473-8877-ffa1d1921ed4" width="50%"></a>  

**Sodium + MoreCulling:** ~490 fps  
<a href="https://github.com/user-attachments/assets/7e90af00-d086-4368-9952-58093b21ee93"><img alt="Sodium and MoreCulling" src="https://github.com/user-attachments/assets/7e90af00-d086-4368-9952-58093b21ee93" width="50%"></a>  

As you can see, MoreCulling has a large improvement when rendering paintings. With both Vanilla and Sodium.

## How it works
For some reason, mojang renders every single painting as if each block was its own painting. So between every block, the painting renders its border within itself. You can't see it, but its affecting your performance.
We simply stop rendering these if its not the outside of the frame.
We also do some culling checks and remove the back of the painting if you can't see it.