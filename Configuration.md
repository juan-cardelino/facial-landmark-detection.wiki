The configuration is managed by a json file

## Path

Direction of all folder path.

### Model_dir

Direction of the folder where the face and landmark detection models are stored. Defaul "data"

### Input_dir

Direction of the folder where the images to process by [facial_feature_from_file][from_file] program are stored. Default "input"

### Output_dir

Direction of the folder for the outputs of [facial_feature_from_video][from_video], [camera_to_video][camera_to_video], [roll_angle][roll_angle] and [yaw_angle][yaw_angle] programs. Default "output"

###  Aligned_gir

Direction of the folder for the outputs of the third stage of [facial_feature_from_file][from_file] program. Default "aligned"

### Json_dir

Direction of the folder for the outputs of the firts and second stages of [facial_feature_from_file][from_file] program. Default "json"

## Pipeline

Independet configuration of all the programs.

### From_video

Configuration of [facial_feature_from_video][from_video] program.

#### Calculate_feature

Condition that controls if facial feature are calculated (calculate_feature = 1) or not (calculate_feature = 0). Default 1

#### Video_file

Direction and file name of the video to process, if video_file = 0, the video to process is taken from the camera. Default "output/video"

#### Video_output

Name of the file of the video output. Default "feature_from_video"

#### Video_detect

Name of the file of the image output. Default "video_detect"

#### Saving_format

Intager that configurates the output saving format. 

> 1: Video
>
> 2: Video and image
>
> 3: Image

Default 2.


### From_file

Configuration of [facial_feature_from_file][from_file] program.

#### Etapas

Configurates the number or stages to carry out. Default 3

#### Minimo_ancho_de_cara

Configurates the minimun width of faces big enough to process. Default 100

### Camera_to_video

Configuration of [camera_to_video][camera_to_video] and [show_video][show_video] programs.

#### Cap_input

Direction where to take the camara cature from. Default 0

#### Video_output

Name of video output of camera_to_video and video input of show_video. Default "video"

#### video_length

Intager that restrict the maximum amount of frames in camera_to_video. Default 100

### Camera_control

Configuration of [roll_angle][roll_angle] and [yaw_angle][yaw_angle] programs.

#### Cap_input

Direction where to take the video cature from. Default 0

#### Roll_output

Name of video output of roll-angle. Default "roll_angle"

#### Yaw_output

Name of video output of yaw-angle. Default "yaw_angle"

### Binarizar_dataset

Configuration of [reducir_y_binarizar_dataset][reducir_y_binarizar_dataset], [control_database_binarizada][control_database_binarizada] and [control_database_continuous][control_database_continuous] programs.

#### Dataset_dir

Direction of the input dataset jsons to reducir_y_binarizar_dataset, control_database_headpose and control_database_continuous. Default "FFHQ_json_features"

#### Dataset_binarizada

Direction and name of the output of reducir_y_binarizar_dataset and input of control_database_binarizada. Default "ffhq_feature_dataset_binarizado"

### Color_dataset

Configuration of [reducir_y_color_dataset][reducir_y_color_dataset] and [control_database_color][control_database_color] programs. 

#### Dataset_input

Direction and name of the input dataset to reducir-y-color-dataset. Default "ffhq-dataset-v2"

#### Dataset_output

Direction and name of the output of reducir_y_color_dataset and input of control_database_color. Default "ffhq_dataset_color"

## General

General configuration for many programs and modules

### Resize

Configurates the size of the images and videos shown in screen. Default [1920, 1080] (full screen)

### Face detection model

Name of the face detection model file. Deafult "haarcascade_frontalface_alt2.xml"

### Face detection model_url

URL link to download the face detection model. Default "https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_frontalface_alt2.xml"

### Landmark detection model

Name of the landmark detection model file. Default "LFBmodel.yaml"

### Landmark detection model_url

URL link to download the face detection model. Default "https://github.com/kurnianggoro/GSOC2017/raw/master/data/lbfmodel.yaml"

### Json_suffix_detect

Suffix of the json files that have face and landmark detection. Default "detection'

### Json_suffix_data

Suffix of the json files that have facial features calculations. Default "data"


[from_file]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#facial_feature_from_file
[from_video]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#facial_feature_from_video
[camera_to_video]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#camera_to_video
[show_video]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#show_video
[roll_angle]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#roll_angle
[yaw_angle]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Programs#yaw_angle
[reducir_y_color_dataset]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#reducir_y_color_dataset
[reducir_y_binarizar_dataset]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#reducir_y_binarizar_dataset
[control_database_color]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#control_database_color
[control_database_binarizada]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#control_database_binarizada
[control_database_headpose]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#control_database_headpose
[control_database_continuous]:https://github.com/juan-cardelino/facial-landmark-detection/wiki/Database#control_database_continuous



















