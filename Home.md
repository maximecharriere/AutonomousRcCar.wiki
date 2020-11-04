<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/car.jpg" alt="Car picture" width=80%></img>

## Abstract

### Context and objectives
Nowadays, the theme of **autonomous cars** is becoming increasingly important in the automotive industry, so this work consists of designing a miniature of it with the following three objectives:
1. [Road tracking](https://github.com/maximecharriere/AutonomousRcCar/wiki/Road-tracking)
1. [Traffic sign detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Signalling-detection)
1. [Obstacle detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Obstacle-detection)

### System and algorithms
A 1/10th scale **electric car** was used, with an on-board computer (*Raspberry Pi 4*), a neural network processor (*Coral USB Accelerator*), a camera, a distance sensor and a battery.

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/CarComponents.png" alt="Car components" width=70%></img>

The road is tracked by an image processing which isolates the lines and determines the trajectory and curvature of the road.

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/Road.png" alt="Road tracking result" width=50%></img>

The traffic sign detection algorithm uses a camera and **three artificial neural networks** to locate and classify signs.
1. In the first network, a **convolutional neural network** compute additional information from the image such as contrast, edges, shape, colour, etc. 
1. Then with this inforamtions, a second network predicts the probable position of traffic sign in the image.
1. The last network will then classify the type of sign at each predicted position

<img src="https://github.com/maximecharriere/AutonomousRcCar/blob/master/Images/Doc/ObjectDetectionCorRogne.png" alt="Sign detection result" width=70%></img>

**Obstacle detection** is possible thanks to an ultrasound sensor on the front of the car.

### Results
**Obstacle detection** uses a simple process and therefore has a very low latency. However, objects of a certain shape and small size are not detected systematically.  
**Traffic sign detection** is fast and reliable thanks to the robustness of the algorithm and the use of a processor specially designed for processing neural networks.  
**Road tracking** is currently not fast and reliable enough, as image processing is very resource-intensive for the processor.

## More informations
### My Bachelor thesis report
This work was done as part of my **Bachhelor thesis**. Find the final report [here](https://github.com/maximecharriere/AutonomousRcCar/raw/master/TB%20documents/Rapport/Rapport.pdf) (only in french, sorry).  
### My inspirations
* [Self Driving RC Car](https://zhengludwig.wordpress.com/projects/self-driving-rc-car/) (by Zheng Wang)
* [DeepPiCar](https://towardsdatascience.com/deeppicar-part-1-102e03c83f2c) (by David Tian)
* [Curved Lane Detection](https://www.hackster.io/kemfic/curved-lane-detection-34f771) (by kemfic)

## LET'S START !
First of all, we will [build the car, the road and the signs](https://github.com/maximecharriere/AutonomousRcCar/wiki/Hardware).  
Then we will [install the raspberry](https://github.com/maximecharriere/AutonomousRcCar/wiki/Installation).  
Once everything is ready, the programming can begin.  
I will start by explaining the [structure of my program](https://github.com/maximecharriere/AutonomousRcCar/wiki/Program-structure) so that you can get off to a good start.  
It will then be time to tackle the three main algorithms:
* [Road tracking](https://github.com/maximecharriere/AutonomousRcCar/wiki/Road-tracking)  
* [Traffic sign detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Signalling-detection)  
* [Obstacle detection](https://github.com/maximecharriere/AutonomousRcCar/wiki/Obstacle-detection)  
     
   
### **Good luck!**