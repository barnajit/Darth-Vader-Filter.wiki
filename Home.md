Bored of existing Instagram filters. Thought of creating my own. 
Why not use existing Depth Estimation models (FCRN in this case, can use the latest Google pixel model too) to highlight yourself and darken/blur the background based on the distance. Sounds cool. Lets try.

1. Read about depth estimation
2. Read the paper and get the resource code from https://github.com/iro-cp/FCRN-DepthPrediction   
   Cool thing is that depth is being estimated from the single image itself. 
   NOTE : You can also use the recently open sourced depth estimation model  by google, however it doesn't have incremental 
   depth estimate and is more like foreground detection, so you won't be able to vary your desired effect as a function of 
   depth. 

3. Run **aise.py** . Filter the depth map and further process the image to create a seamless smooth result. 
4. Play around with parameters. A lot of cool stuff can be done when we know the depth map of an image.

Example Result : The Darth Vader filter (That's me :), and the photo was clicked in Elephant Falls, Meghalaya)  
![](https://github.com/barnajit/Darth-Vader-Filter/blob/master/result.gif)