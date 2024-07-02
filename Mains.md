## Facial feature

### facial-feature-from-file

This program calculate facial features from images in an input folder and save then in a json file

It starts by loading initial setup from configuracion.json

The program has 3 stages. 
The first stage read all the images in the input folder, detects if there is any face and save the corresponding landmarks. 
The second stage calculate facial features from the landmarks previously found. 
The third stage cropp the images with faces to the boundingbox of the biggest face. 

### facial-feature-from-video

This program calculate facial features from a video capture and save them in another video

It starts by loading initial setup from configuracion.json

The program separates the video capture by frames, for each frame it detects if there is any face, if there is, it calculates the facial features. All frames are save in an output video and/or independent images, depending on the initial setup.

## Tools

### camera-to-video

This program takes a camera capture and transforms it into a video file.

It starts by loading initial setup from configuracion.json

The program takes camera videos and separates it by frames, then saves all the frames in a video output

### show-video

This program takes a video an show on screen

It starts by loading initial setup from configuracion.json

The program separate the video capture by frames and show them on creen.
