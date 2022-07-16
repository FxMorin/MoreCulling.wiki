**MoreCulling has an API to allow mods to take full advantage of the extra performance.**  
  
## Using JitPack + Gradle
Including the API in your project using Jitpack  
1. Head over to: https://jitpack.io/#fxmorin/MoreCulling  
2. Pick the version you want and select `Get it`  
3. Include the API using the link provided by JitPack. Should something look like this: `modImplementation 'com.github.fxmorin:MoreCulling:v0.5.1'`
4. Reload Gradle and that's it, the API can now be used in your mod.
Now you can follow the ~~API Docs~~ **Coming Soon** to use the API correctly  
  
Use a [Mixin Config Plugin](https://github.com/SpongePowered/Mixin/blob/master/src/main/java/org/spongepowered/asm/mixin/extensibility/IMixinConfigPlugin.java) to fix conflicts.