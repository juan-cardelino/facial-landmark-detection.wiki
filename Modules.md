# Find_landmark

This module find landmarks from images in a folder and save them in a json file.

#### find_landmarks(imagenes, ...)

This function take a list of images and other setup variables. It finds if there are faces in the image, if there are faces, it calculate their landmark and save them in a json file.

#### save_in_json(to_save, name, json_dir = "Json", json_suffix = 'deteccion')

This sub function, takes dict and saves it in a json file.

# Procesamiento

This module main functions use the landmarks to calculte all facial features and save them in a json file. The other functions are algebraic operations use to calculate facial features.

### Main functions

#### load_landmarks(json_file, max_faces, json_dir = 'json')
 
This function takes the name and direction of json file as json_file and json_dir, also takes the amount of faces to unpack as max_faces (unpack minimun between max_faces and faces able in json). It returns the image file name, arrays with landmarks of right_eye, left_eye, forehead, mouth and boundingbox of every face, also returns the amount of faces unpacked.

#### calculate_facial_feature(right_eye, left_eye, forehead, mouth)

This function takes the right eye, left eye, forehead and mouth landmarks to calculate all facial features.

#### save_features()

This function takes the calculated facial features and save them in a json file.

### Useful functions

#### norm(v)

This algorith takes a vector as v and returns its two-dimensional norm.

#### dot_product(v, u)

This function takes two vectors as u and v and returns the dot product of the two vectors

#### proyection(v, u)

This function takes two vectors as u and v and returns the proyection of v in u

#### change_base(vector, axis)

This function takes a vector and a axis, and return the proyections of the vector in the axis and its perpendicular counterpart

#### get_x_y(a)

This function takes as input a two dimensional array and return the first two columns.

#### get_best_ellipse_radius(points, angle)

This function takes a 6 points array and an angle. It calculate the parameters of the ellipse that best fits base on the radius from the point centroid. This parameters are return in a dict.

# Graficar

This module takes frames and graph basic objects in it.

### Functions

#### graph_circle(frame, a, color, thickness)

This function takes a frame, an array of points as a, a color and a tickness. It graphs all the point with the given color and thickness in the frame. It return the frame.

#### graph_ellipse(frame, ellipse_values, color, thickness)

This function takes a frame, ellipse values, a color and thicknees. It return the frame with the ellipse graphed.

#### graph_face_section(frame, right_eye=[], left_eye=[], mouth=[], forehead=[], color = (255, 0, 0))

This function takes a frame, face sections (up to four) as array and a color. It return the frame with all sections graphed.

#### graph_eyes(frame, right_eye_centroid, left_eye_centroid, rigth_eye_ellipse_values, left_eye_ellipse_values, color = (0, 255, 0))

This function takes a frame, eyes centroids, eyes ellipse values and a color. It return the frame with the centoroids and ellipse graphed

#### graph_projection(frame, origin, axis, distance, color = (0, 0, 255))

This function takes a frame, an origin point, axis, distance and color. It returns the frame with a line from origin to distance in axis direction graphed.

#### boundingbox(frame, boundingbox, color)

This function takes a frame boundingbox and color. It returns a frame with the boundingbox graphed.

#### graph_letter(frame, letter, coordenate, color, thickness)

This function takes a frame, letter, coordenate, color and thickness. It returns the frame with the letter graphed in the coordenate.

#### graph_axis(frame, origin, axis, length, color = (255, 255, 255))

This function takes a frame, an origin point, axis, length and color. It returns the frame with a line from lenght in -axis direction to lenght in axis direction graphed.

# Alinear 

This module functions cropp and rotate images

### Functions

#### get_json_data(image, json_dir, json_suffix)

This function takes an image name and othe setup values. It returns the image file name, the boundingbox and face angle.

#### cropp(frame, boundingbox, percentage = 0)

This function takes a frame, boundigbox and a scaling factor. It sacle the bounding box by the scaling factor and cropp the image by the scaled boundingbox. It return the frame cropped

#### rotate(frame, boundingbox, angle)

This function takes a frame, a bounding box and a face angle. It returns the frame rotated by the face angles, using the boundingbox center as origin.

# Elipse

This module is use to aproximate the landmarks of the eye into an elipse by conic least squares.

### Functions

#### get_ellipse(center, major, ratio, rotation, n_points)

This function takes as input the center, major axis, ratio (major axis/minor axis) and rotation of the ellipse, also the amount of points. It returns an array with points of the ellipse, the array has a length equal to the amount of points.

#### get_random_ellipse(center, n_points)

This function takes the center of the ellipse and the amount of points. It randomize the major axis, ratio and rotation. It use the function get_ellipse with the randomized parameters, obteining the points of the random ellipse. It returns an array with the points of the random ellipse.

#### get_best_ellipse(points)

This function takes the points. It stimates the parameters of the ellipse and returns them in a dict.

#### fit_ellipse(x, y)

This function takes two array, ones with the x coordenate of the points and other with the y coordenate. It use the Halir y Flusser algorithm "Numerically stable direct least squares fitting of ellipses" to estimate cartesian coefficients of the conic that best fits the points. It returns this coeficients in an array.

#### cart_to_pol(coeffs)

This function takes an array with the cartesian coefficients of the conic and transform them into the parameters of the ellipse. It returns this parameters in a dict.

#### get_best_ellipse_conical(points)

This function takes the points and use the functions [fit_elipse](#fit_ellipsex-y) and [cart_to_pol](#cart_to_pol) to get the parameters of the elipse that best fit the points. This parameters are return in a dict.

# More information
Find more about the programs inner workings on [miro/Modulos](https://miro.com/app/board/uXjVKVwTq8w=/)
