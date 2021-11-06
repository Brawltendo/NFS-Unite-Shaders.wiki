This shader replaces NFS Heat's original motion blur.

# Comparison between original and custom shaders
![](https://github.com/Brawltendo/NFS-Unite-Shaders/blob/master/MotionBlur_Original.png)  
![](https://github.com/Brawltendo/NFS-Unite-Shaders/blob/master/MotionBlur_New.png)  
**Top is the original shader, bottom is the replacement. Individual samples are easier to see in the original shader despite the sample count being higher (24 samples), while the new shader uses fewer samples (20 samples) in return for slightly more noise in order to break up the sampling artifacts.**  

![](https://github.com/Brawltendo/NFS-Unite-Shaders/blob/master/MotionBlur_1.png)  
**The new shader also clamps the blur, so fast rotating objects like wheels won't affect the overall blur outside the object's bounds.**

