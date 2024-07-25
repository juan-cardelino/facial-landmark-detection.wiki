# Programs

## reducir_y_color_dataset

This program take the [FFHQ metada](https://drive.google.com/file/d/16N0RV4fHI6joBuKbQAoG34V_cQk7vxSA/view). It returns a json with a selection of FFHQ metada and extra color data calculate by the program.
The color data is calculated using the mean pixels

## reducir_y_binarizar_dataset

This program takes the feature [FFHQ dataset](https://github.com/DCGM/ffhq-features-dataset). It returns a json with a selection of feature FFHQ metadata binarized

## control_database_color

This program takes the [reducir_y_color_dataset](#reducir_y_color_dataset) json output. It calculates how many images were correctly detected and plots the colors of the images discriminating which were detected or not.

## control_database_binarizada

This program takes the [reducir_y_binarizar_dataset](#reducir_y_binarizar_dataset) json out. It calculates how many images were correctly detected, then calculates a confusion matrix for every atribute in the binarized metada, finally calculates accuracy and shows it in consol.

## control_database_headpose

This program takes the feature [FFHQ dataset](https://github.com/DCGM/ffhq-features-dataset). It extracts the headpose metada and trys many umbrals for the binarization of the data, it calculates a confusion matrix for every binarization and calculates which was the best. It display the best umbral in consol

## control_database_continuous

This program takes the feature [FFHQ dataset](https://github.com/DCGM/ffhq-features-dataset). It calculates how many images were correctly detected, then extracts the headpose metadata and plots the headpose angle discriminating which were detected or not

# Modules

## control_dataset

#### intersection(A, B, condition=True)

This function takes 2 list (A and B) and a condition. If condition in true, return a list with the elements in A that are in B, in not, returns a list with the elements in A that ar not in B. 

#### takeout_0(a)

This function takes a list of sting numbers with left 0 (ex: 0001) and return a list of string number without left 0 (ex:1)


# More infromation 

Find more about face database on [database analisis](https://docs.google.com/document/d/1A-Hj8deddx7jbpfZL--i_uNM0AxQyMDht6pDvQSzAeI/edit#heading=h.b1rjqzjx85r9)

Find more about the programs inner workings on [miro/Database](https://miro.com/app/board/uXjVKVwTq8w=/)