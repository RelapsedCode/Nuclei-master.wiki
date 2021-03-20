Welcome to the Nuclei-master wiki!

Project overview
Nuclei is made so the user can easily select color values, apply simple morphological operations and output the number of pixels and the percentage, of the selected colors. It is used to calculate the percentage of the healthy cell and the cancer cells. It bundles the most frequently used OpenCV functions for image processing.

User manual
How the progam is supposed to work. Lets say that you should separate two colours. First you need the HSV values of these colours. When we havea good result we can save the first result by pressing Q. 
After that we have to select the second colour for which we would like to count the pixels. 
The left of the space will be filled automatically with red pixels.
Currently the program support manual selection of two colors.

Place the desired image in "..\nuclei\images\source-img.jpg". The image has to be in jpg format
K - convert RGB colour to HSV colorspace
N, M - load default values
Q - save the image as image 1