<a href="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/car.jpg">
<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/car.jpg" alt="Car picture" width=70%></img>
<\a>  
## Abstract

### Context and objectives
Nowadays, the theme of **autonomous cars** is becoming increasingly important in the automotive industry, so this work consists of designing a miniature of it with the following three objectives:
1. [Road tracking](https://github.com/maximecharriere/AutonomousRcCar/wiki/Road-tracking)
1. [Traffic sign detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Signalling-detection)
1. [Obstacle detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Obstacle-detection)

### System and algorithms
A 1/10th scale **electric car** was used, with an on-board computer (*Raspberry Pi 4*), a neural network processor (*Coral USB Accelerator*), a camera, a distance sensor and a battery.

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/CarComponents.png" alt="Car components" width=50%></img>

The road is tracked by an image processing which isolates the lines and determines the trajectory and curvature of the road.

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/Road.png" alt="Road tracking result" width=30%></img>

The traffic sign detection algorithm uses a camera and **three artificial neural networks** to locate and classify signs.
1. The first network predicts the probable position of traffic sign in the image.
1. Then for each prediction, a **convolutional neural network** compute additional information from the image such as contrast, edges, shape, colour, etc. 
1. The last network will use this data to classify the type of sign.

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/ObjectDetectionCorRogne.png" alt="Sign detection result" width=50%></img>

**Obstacle detection** is possible thanks to an ultrasound sensor on the front of the car.

### Results
**Obstacle detection** uses a simple process and therefore has a very low latency. However, objects of a certain shape and small size are not detected systematically.  
**Traffic sign detection** is fast and reliable thanks to the robustness of the algorithm and the use of a processor specially designed for processing neural networks.  
**Road tracking** is currently not fast and reliable enough, as image processing is very resource-intensive for the processor.