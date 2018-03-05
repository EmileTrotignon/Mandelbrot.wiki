A CPU fractal generator in python, with a tkinter GUI (highschool project).

Uses numba's decorator @jit for optimisation which is vital, it take computing times from the 20 minutes range to the 30 seconds range (it depends on the size and quality of the picture of course)

The image library used is PILLOW (a PIL fork for python 3)

The easiest parts to make parallel were, using the multiprocessing module. Some harder parts were not, because they needed more sophisticated communication between the different processes. I tried to look up how to do GPU computation with python, but it seemed to complicated.

This softare includes : 
* Mainbrot.py, a module that just computes pictures given complex coordinates and information on coloration and different image characteristics.

* Zoomobrot.py, a module that allows you to create videos of zoom on the mandelbrot set (https://www.youtube.com/watch?v=P1b5j5SNhuM see here for example, though the zoom is very slow). The output is a set of png picture, you need another software to make it into a full fledged video (I used adobe after effect)

* MandelGUI.py, the GUI of the project. Allows to explore the set using simple mouse controls ( left click somewhere to zoom to it, right click to unzoom, middle click to translate the picture). There are a lot of settings (if you want to zoom a bit deep you need to increase iterations, its not automatic). An interresting setting to change is the exponant, it complety change the shape of the fractal.

* Animation Exposant.py is not up to date, but it was supposed to create animation of a change of exponant. I did not upload the results.

Theses modules are the only one you can launch as a user, the other are called through 

* SaveGUI.py A part of the GUI, it allows you to save picture you are exploring. A quick save just save the current image sowed by the GUI, a full save computes a new image, allowing you to change the settings just for the save (every relevent setting is available). 

* DegradeGUI.py is another part of the GUI, which allows you to change the shading used to colour the image. The default setting is the one I found to be the most beautiful and is stored in "quatre.png" (there was 4 colours at one point)

The comments are in both french and english in the GUI part for my physics teacher understood only french and he needed to correct that part. The picture generating part is commented only in english.