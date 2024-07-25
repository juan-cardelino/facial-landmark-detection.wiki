## Facial feature

### facial_feature_from_file

This program calculate facial features from images in an [input folder](https://github.com/juan-cardelino/facial-landmark-detection/wiki/Configuration#path) and save them in a json file

It starts by loading initial setup from [configuracion][configuration].json

The program has 3 stages. 

The first stage read all the images in the input folder, creates a list of them and use the [find_landmark module](https://github.com/juan-cardelino/facial-landmark-detection/wiki/Modules#find_landmark) to find if there are faces in each image. If there are faces in an image, the corresponding landmarks are calculated and saved.

The second stage use the previously found landmarks and the [procesamiento module](https://github.com/juan-cardelino/facial-landmark-detection/wiki/Modules#procesamiento) to calculate all facial features and save them

The third stage use the [alinear module](https://github.com/juan-cardelino/facial-landmark-detection/wiki/Modules#alinear) to rotate the image to line up the biggest face and cropp ir by the bounding box.

### facial_feature_from_video

This program calculate facial features from a video capture and save them in another video

It starts by loading initial setup from [configuracion][configuration].json

The program separates the video capture by frames, for each frame it detects if there is any face, if there is, it calculates the facial features. All frames are save in an output video and/or independent images, depending on the [configuracion](https://github.com/juan-cardelino/facial-landmark-detection/wiki/Configuration#saving_format).json saving_format.

## Tools

### camera_to_video

This program takes a camera capture and transforms it into a video file.

It starts by loading initial setup from [configuracion][configuration].json

The program takes camera videos and separates it by frames, then saves all the frames in a video output

### show_video

This program takes a video and shows it on screen

It starts by loading initial setup from [configuracion][configuration].json

The program separate the video capture by frames and show them on screen.

### roll_angle

This program takes a video and estimates the roll angle of the faces present in the video.

It starts by loading initial setup from [configuracion][configuration].json.

The program calculates facial landmarks, then calculates de roll angle of the face.

### yaw_angle

This program takes a video and estimates the yaw angle of the faces present in the video.

It starts by loading initial setup from [configuracion][configuration].json.

The program calculates facial landmarks, then it calculates the face centroid and the face boundingbox center. The distance between this two points is use to calculate the yaw angle.

# More information
Find more about the programs inner workings on [miro/Programas](https://miro.com/app/board/uXjVKVwTq8w=/)

[configuration]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Configuration
***
