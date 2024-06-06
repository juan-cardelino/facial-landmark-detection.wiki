# Find_landmark

This module 

# Procesamiento

This module use the landmarks to calculate all facial features

### Functions

#### carga_marcadores(archivo, verbose)

This function takes the name of a file as archivo and a condicion as verbose. If verbose is True, it takes the markers from a json file, if verbose is False it takes the markers from a txt file.

#### extraer_x_e_y(a)

This function takes an array of the points and transform them in two array, one with the x coordeantes and other with the y coordenates.

#### Calculos(right_eye, left_eye, forehead, mouth)

This function takes the right eye, left eye, forehead and mouth landmarks to calculate all facial features.

#### guardar_marcadores()

This function takes the calculates landmarks and save them in a json file.

### Verbose

Verbose is a condition that make certain parts of the code work. 

If verbose is equal or greater than 1, the code executes the calculations and save the results in a json file.

If verbose is equal or greater than 2, the code also shows the image with some calculations shown.

If verbose is equal or greater than 3, the code also prints the calculated parameters in the command window

# Graficar

# Elipse

This module is use to aproximate the landmarks of the eye into an elipse by conic least squares.

### Functions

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

#### get_best_ellipse_alt(points)

This algorithm takes the points and use the functions fit_elipse and cart_to_pol to get the parameters of the elipse that best fit the points. This parameters are return in a dict.
