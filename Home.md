Welcome to the Voelkeries Crusaders wiki!

## Description

## How to use this page
I recommend just documenting how the classes and functions you wrote work, so we have an understanding if we want to use them.

## Setting up FreeGlut on Win32
In order to develop with OpenGL on Windows, we need access to the OpenGL API. I started using freeglut's extension functions so I recommend installing this one.
This link will take you to the prepackaged freeglut binary packages:
http://www.transmissionzero.co.uk/software/freeglut-devel/
Within it, you should open up the Readme.txt and move the files as necessary. The txt is pretty self explanatory but I ran into a problem where it was trying to link with freeglutd.lib instead. I just renamed freeglut.lib inside of /lib to freeglutd.lib and it seemed to work. I was also able to start the program without adding mainCRTStartup to the entry point.

