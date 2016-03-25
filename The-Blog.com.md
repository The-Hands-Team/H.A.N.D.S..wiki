# Gesture Based File Explorer -- now in 3D!

The goal of our project is to present a gesture-controlled file system navigator. Gesture control is becoming more and more present in Virtual Reality and Augmented Reality. However, these technologies have not yet entered the consumer sphere. This project aims to bring gesture control to the desktop environment to bridge that gap between current and upcoming technologies.

The concept is to display files and directories in a three-dimensional space and to allow the user to interact with these objects using hand gestures.

## Gesture Capture

The core technology that enables this project is the [Leap Motion](https://www.leapmotion.com/). This device uses infrared cameras to detect any hands in its field of view in real-time. The Leap Motion includes an API that exposes a large amount of information about the hands: position information for the palm and fingers (even down to the metacarpal level), vectors representing finger point direction, degree of openness of the fingers, as well as some built-in gesture recognition (such as swiping in a direction or tracing a circle with a finger). The API also allows for the recognition of custom gestures based on all of this data. We use this to enable gesture-based navigation and operations in the file system.

## 3D Graphics

To display the file system in 3D, we chose to use Irrlicht, an open-source graphics engine. We selected it because it is free and simple to use, but powerful enough to meet the display needs of this project. Also, the graphics section of our project is designed to be portable, being able to interface to OpenGL if nothing better is found on the system; this ensures that it can run anywhere.

![](https://github.com/MeapLotion/LeapTop/blob/master/media/Screenshot%20from%202016-03-25%2015-45-32.png)

## Interface and Interaction Design

One obstacle with this project is interface design. This includes designing the display of the file system as well as selecting gestures that the user can use to control the program. The display should be clean, informative, and visually appealing, while the input gestures should be intuitive and easy to perform. To facilitate this, we are working closely with a graphic designer; here are some concept videos that capture the look and feel, as well as some features, of our ideal final project.

[Video 1](https://drive.google.com/file/d/0Bxfxe-7vhx7OVmw4emFJSklNOUk/view?usp=sharing)  
[Video 2](https://drive.google.com/file/d/0Bxfxe-7vhx7OTm9rZVpvNHV5MFk/view?usp=sharing)

## Progress So Far

For our project, we have created a solid infrastructure for each major technology it utilizes. Our chief Leap Motion Engineer has implemented several basic gestures and started the ground structure for creating more extravagant gestures. On the graphics side, Irrlicht is able to see the current directory and properly display its contents. Soon, more impressive graphics features will be added such as animations and a graphical representation of the overall directory structure. For our application, we have created three separate threads that it is run on: the Leap Motion controller, the main controller (which interprets the gestures and maps them to commands), and the graphics thread.

## What's Next?

Now that our project has a good infrastructure and all of its components are talking to each other, it will be much easier for us to add more features. We will be able to add more custom gestures when the needs arises. We plan on adding a graphical representation of the users hands within the 3D space in order to provide the user with a better idea of what objects they are interacting with. Soon, objects will change color in response to user input. In general, the graphics will go through an overhaul to clean up its overall look and feel.