The configuration is managed by a json file

## Path

Direction of all folder path.

### Model_dir

Direction of the folder where the face and landmark detection models are stored.

### Input_dir

Direction of the folder where the images to process by facial-featur-from-file program are stored.

### Output_dir

Direction of the folder for the outputs of facial-featur-from-video, camra-to-video, roll-angle and yaw-angle programs.

###  Aligned_gir

Direction of the folder for the outputs of the third stage of facial-feature-from-file program.

### Json_dir

Direction of the folder for the outputs of the firts and second stages of facial-feature-from-file program.

## Pipeline

Independet configuration of all the programs.

### From_video

Configuration of facial-feature-from-video program.

#### Calculate_feature

Condition that controls if facial feature are calculated (calculate_feature = 1) or not (calculate_feature = 0).

#### Video_file

Direction and file name of the video to process, if video_file = 0, the video to process is taken from the camera.

#### Video_output

Name of the file of the video output.

#### Video_detect

Name of the file of the image output.

#### Saving_format

Intager that configurates the saving method of the output, if saving_format < 3, video format, if saving_format > 1, image format. If saving_format = 2, both methods are use.

### From_file

Configuration of facial-feature-from-file program.

#### Etapas

Configurates the number or stages to carry out.

#### Minimo_ancho_de_cara

Configurates the minimun width of faces big enough to process.

### Camera_to_video

Configuration of camera-to-video and show-video programs.

#### Cap_input

Direction where to take the camara cature from. Default 0

#### Video_output

Name of video output of camera-to-video and video input of show-video. Default "video"

#### video_length

Intager that restrict the maximum amount of frames in camera-to-video. Default 100

### Camera control

Configuration of roll-angle and yaw-angle program.

#### Cap_input

Direction where to take the video cature from. Default 0

#### Roll_output

Name of video output of roll-angle. Default "roll_angle"

#### Yaw_output

Name of video output of yaw-angle. Default "yaw_angle"

"pipeline": {
        
        },
        "binarizar dataset": {
            "dataset_dir": "FFHQ_json_features",
            "dataset_binarizada": "ffhq-feature-dataset-binarizado",
            "verbose": 0
        },
        "color dataset":{
            "dataset_input": "ffhq-dataset-v2",
            "dataset_output": "ffhq-dataset-color",
            "verbose": 0
        }























