# Find_landmark

This module find landmarks from images in a folder and save them

### find_landmarks(imagenes)




# Procesamiento

This module use the landmarks to calculate all facial features

### Main functions

#### carga_marcadores(file, max_faces, json_dir = 'json')

#### load_landmarks(json_file, json_dir = 'json',  max_faces = 1)
 
This function takes the name and direction of json file as json_file and json_dir, also takes the amount of faces to unpack as max_faces (unpack minimun between max_faces and faces able in json). It returns the image file name, arrays with landmarks of right_eye, left_eye, forehead, mouth and boundingbox of every face, also returns the amount of faces unpacked.

#### Calculos(right_eye, left_eye, forehead, mouth)

This function takes the right eye, left eye, forehead and mouth landmarks to calculate all facial features.

#### guardar_marcadores()

#### save_features()

This function takes the calculated facial features and save them in a json file.

### Useful functions

#### norma(v)

#### norm(v)

This algorith takes a vector as v and returns its two dimention norm.

#### producto_escalar(u, v)

#### dot_product(u, v)

This algorithm takes two vectors as u and v and returns the dot product of the two vectors

#### cambio(vector, eje_u)

#### axis_projection(vector, axis)

This algorithm takes a vector and a axis, and return the proyections of the vector in the axis and its perpendicular counterpart

#### extraer_x_e_y(a)

#### get_x_y(a)

This algorithm takes as input a two dimensional array and return the first two columns.

#### get_best_ellipse_radius(points, angle)

This algorithm takes a 6 points array and an angle. It calculate the parameters of the ellipse that best fits base on the radius from the point centroid. This parameters are return in a dict.

# Graficar

# Elipse

This module is use to aproximate the landmarks of the eye into an elipse by conic least squares.

### Functions

#### get_x_y(a)

This algorithm takes as input a two dimensional array and return the first two columns.

#### get_ellipse(center, major, ratio, rotation, n_points)

This algorithm takes as input the center, major axis, ratio (major axis/minor axis) and rotation of the ellipse, also the amount of points. It returns an array with points of the ellipse, the array has a length equal to the amount of points.

#### get_random_ellipse(center, n_points)

This algorithm takes the center of the ellipse and the amount of points. It randomize the major axis, ratio and rotation. It use the function get_ellipse with the randomized parameters, obteining the points of the random ellipse. It returns an array with the points of the random ellipse.

#### get_best_ellipse(points)

This algorithm takes the points. It stimates the parameters of the ellipse and returns them in a dict.

#### fit_ellipse(x, y)

This algorithm takes two array, ones with the x coordenate of the points and other with the y coordenate. It use the Halir y Flusser algorithm "Numerically stable direct least squares fitting of ellipses" to estimate cartesian coefficients of the conic that best fits the points. It returns this coeficients in an array.

#### cart_to_pol(coeffs)

This algorithm takes an array with the cartesian coefficients of the conic and transform them into the parameters of the ellipse. It returns this parameters in a dict.

#### get_best_ellipse_conical(points)

This algorithm takes the points and use the functions fit_elipse and cart_to_pol to get the parameters of the elipse that best fit the points. This parameters are return in a dict.
