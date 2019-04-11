# 1.Welcome to SDC Fundamentals: Featuring Apollo
## 1.3.What is Self-Driving?    
### Core Modules of Apollo: 
Localization, Perception, Prediction, Routing, Planning, Control    
## 1.6.Apollo Team and Architecture   
### Apollo platform frame work consists of:
Reference Vehicle Platform, Reference Hardware Platform, Open Software Platform, Cloud Service Platform
## 1.7.Reference Vehicle and Hardware Platforms                 
CAN (Controller Area Network), GPS (Global Positioning System), IMU (Inertial Measurement Unit),        
LiDAR (a array of pulse lasers), Camera (capture the image data), Radar (detect obstacles)      
## 1.8.Open Software Stack        
### Real-time Operating System (ROTS)    
Ubuntu Linux operating system, Apollo kernel           
### Run-time Framework: Robot Operating System (ROS)
Shared memory, Decentralization, Data compatibility: Protobuf     
### A layer of application modules     
MAP engine, Localization, Perception, Planning, Control, End-to-end driving, Human-Machine Interface (HMI)  
## 1.9.Could Service      
HD Map, Simulation, Data Platform (Apollo Scape), Security, Over-The-Air (OTA), Intelligent Voice System (DuerOS)  
### Annotated data with labels:          
Traffic Lights Data, Obstacles with Bounding Boxes, Semantic Segmentation Data             
# 2.HD Maps    
## 2.4.Localization, Perception, Planning with Maps
Region of Interest (ROI): improve both detection accuracy and speed   
## 2.5.Apollo HD Map            
OpenDRIVE format: industry-wide mapping standard                        
### Standard OpenDRIVE vs. Apollo OpenDRIVE                  
#### Application Scenario                           
Standard OpenDRIVE: Primarily used in simulation scenarios                 
Apollo OpenDRIVE: Primarily applied to real-world self-driving scenes                          
#### Elemental Form Expression                                               
Standard OpenDRIVE: Describe lane shape using curve equations and offsets based on reference line                  
Apollo OpenDRIVE: Describe element shapes using absolute coordinate sequences   
#### Elemental Richness          
Standard OpenDRIVE: Provide common element types such as Road, Junction, Signal, and Object                   
Apollo OpenDRIVE: Refine element expression and enrich element attributes. Such as adding new no-parking areas, crosswalks, deceleration belts, stop lines, parking allowance signs, deceleration allowance signs, etc               
#### Adaptive Driver-less algorithm               
Standard OpenDRIVE: N/A                 
Apollo OpenDRIVE: Integrate Baidu's driver-less experience to enhance the feasibility and reliability of driver-less algorithmes     
## 2.6.Apollo HD Map Construction    
### Apollo HD Map Construction                     
Data Sourcing: Road
Data Processing: Point Could Registration, Localization          
Object Detection: Object Detection, Point Cloud Classification    
Manual Verification: Lane/Curb, Traffic Light/Sign, Virtual Lane   
Map Products: HD Map, Localization Map, Point Cloud Map              
### Survey Vehicle                  
#### Independently Developed Data Acquisition Vehicle:     
GPS, Inertial Measurement Units (IMU), Antenna, LiDAR, Camera                  
# 3.Localization  
## 3.1.Intro to Localization     
### Common localization measures for self-driving cars:    
GNSS RTK, Inertial Navigation, LiDar Localization, Visual Localization                            
## 3.3.GNSS (Global Navigation Satellite System) RTK (Real Time Kinematic positioning)
### GNSS
Satellites(4), Control Stations, Receivers                      
Distance = C (Speed of Light = 3*10^8 m/s) * Time  
### RTK
Satellites, Base Stations, Receivers          
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/4.jfif)                   
### GPS Pros and Cons              
Accurate with RTK (Pro)                 
Poor Performance in Urban Area and Canyons (Con)                      
Low Frequency Update - 10 Hz (Con)                    
## 3.4.Inertial Navigation    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/5.jfif)      
### Main Components of an Inertial Measurement Unit (IMU):     
Accelerometer, Gyroscope     
### Inertial Navigation Pros and Cons    
High Frequency Update - 1000 Hz (Pro)     
Motion error increases with time (Con)       
### Even a combined GPS and IMU system won't completely solve our localization problem, since if we are traveling in the mountains, or in urban canyons, or worst of all in underground tunnels, then we might go for long periods of time without a GPS update.
## 3.5.LiDAR Localization        
### Matching point clouds:     
Iterative closest point (ICP), Histogram Filter - Sum of Squared Differences (SSD), Kalman filter                 
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/6.jfif)     
### LiDAR Localization Pros and Cons    
Robustness (Pro)     
Difficulty of constructing high-definition maps and keeping update (Con)     
## 3.6.Visual Localization          
Camera data combined with a map and GPS data can localize much batter than camera images alone    
Particle Filter: trees, lane lines     
### Visual Localization Pros and Cons    
Image data is easy to obtain (Pro)     
Lack of three-dimensional information and the reliance on three-dimensional maps (Con)
## 3.7.Apollo Localization    
Inertial navigation solution is used for the prediction step of the Kalman filter            
GNSS and LiDAR localization are used for the measurement update step of the Kalman filter            
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/7.jfif)           
# 4.Perception             
## 4.1.Introduction to Perception    
Convolutional Neural Networks (CNN)
### The perception module outputs are:    
The 3D obstacle tracks with the heading, velocity and classification information          
The output of traffic light detection and recognition    
## 4.3.Computer Vision    
### Four core tasks for perceiving the world:    
Detection: finding out where an object is in the environment    
Classification: determining what exactly the object is    
Tracking: observing moving objects like other vehicles, bicycles, and pedestrians across time   
Semantic Segmentation: matching each pixel in an image with the semantic category, such as road, car, or sky     
### Classifier pipeline:        
Input Data: Images   
Pre-processing: Resizing Images, Rotating, Color Transformation    
Feature: Shape, Wheels                 
Classification: Determine the Class               
## 4.4.Camera Images     
RGB Images: Red, Green, Blue            
## 4.6.Machine Learning 
### Supervised learning:      
The model is taking advantage of ground truth labels created by humans           
### Unsupervised learning:     
Don't provide the ground truth labels, the computer learns on its own to recognize distinctions        
### Semi-supervised learning:    
Combines characteristics of supervised and unsupervised learning using a small amount of label data and a large amount of unlabeled data     
### Reinforcement learning:       
Allows a model to try many different approaches to solve a problem and then measures which approach is most successful         
## 4.8.Backpropagation     
Three-step cycle of neural network training: feed forward, error measurement and backpropagation             
## 4.9.Convolutional Neural Networks    
A type of artificial neural network works particularly well for perception problems, are designed to accept multi-dimensional input including the two-dimensional and three-dimensional shapes that define most sensor data      
## 4.10.Detection and Classification 
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/8.jfif)     
## 4.11.Tracking     
Handles Occlusion & Preserves Identity               
## 4.12.Segmentation
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/9.jfif)     
## 4.13.Apollo Perception         
### ROI:             
Region of Interest    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/10.jfif)          
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/11.jfif)             
## 4.14.Sensor Data Comparisons    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/12.jfif) 
## 4.15.Perception Fusion Strategy     
### Kalman filter algorithm
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/13.jfif) 
### Synchronous fusion:
Updates the measurements from different sensors all at the same time
### Asynchronous fusion:   
Updates the sensor measurements one at a time as they arrive
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/14.jfif)   
# 5.Prediction   
## 5.3.Prediction Approaches    
### Two different prediction approaches: 
Model-based prediction & Data-driven prediction
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/15.jfif)       
## 5.4.Lane-Sequence-Based Prediction    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/16.jfif)       
## 5.5.Obstacle Status   
Position, speed, heading, acceleration, and the position of the object inside the lane segment        
## 5.7.Recurrent Neural Networks     
Recurrent Neural Networks (RNN) are an approach to prediction that takes special advantage of time-series data   
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/18.jfif)     
Multi-layer perceptron network (MLP): a basic network architecture accepts data, feeds the data through multiple hidden layers, and produces an output      
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/17.jfif)       
## 5.8.RNNs for Target Lane Prediction   
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/19.jfif)   
## 5.9.Trajectory Generation     
Notice the position and heading of the vehicle at both points represent the initial state and the final state of a motion model, fit a polynomial model using these two conditions   
# 6.Planning
## 6.3.Routing
### Three inputs of routing:
Map, includes road network and real-time traffic information         
Current position on the map      
Destination      
## 6.4.World to Graph    
Graph consists of nodes and edges      
## 6.5.Grid World     
g value: the cost to travel from the start node to the candidate node   
h value: the estimated cost, or heuristic cost to travel from the candidate node to the goal           
f value: g value + h value
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/20.jfif)
## 6.6.A*     
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/21.jfif)
## 6.8.3D trajectory
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/22.jfif)
## 6.9.Evaluating a Trajectory
Collision-free/obstacle-free, comfortable, viable, and legal trajectories     
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/23.jfif)      
## 6.10.Frenet Coordinates    
S: Longitudinal Axis, D: Lateral Axis
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/24.jfif)      
## 6.11.Path-Velocity Decoupled Planning  
### Two steps of Path-Velocity Decoupled Planning:     
Path planning, speed planning (speed profile)        
### EM Planning     
Path-Velocity Decoupled Planning is also called EM planning           
## 6.12.Path Generation and Selection       
### Cost function could take into account:     
Deviation from the center of the lane     
Distance from obstacles     
Changes in speed and curvature     
Stress on the vehicle    
## 6.13.ST Graph
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/25.jfif)  
## 6.14.Speed Profile
### Constraints might include:     
legal constraints such as speed limits    
distance constraints such as distances from obstacles    
physical constraints on the car such as acceleration limits    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/26.jfif)    
## 6.15.Optimization
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/27.jfif)  
## 6.16.Trajectory Generation for Path Velocity Planning         
Generate multiple candidate paths around other vehicles     
Evaluate candidate paths using a cost function     
Select the lowest cost path       
Use ST Graph for speed planning        
Block off parts of the ST Graph based on the position of other vehicles over time       
Identify the best speed profile for ST Graph subject to constraints in the cost function by optimization engine      
Apply quadratic programming to smooth the path and the speed profile     
Combine the path and speed profile together to construct a trajectory        
## 6.17.Lattice Planning        
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/28.jfif)     
## 6.18.Ending States for ST Trajectories    
### Three groups of ending states:    
Cruising: end at a constant velocity after the planning step     
Following: appear behind a certain car at time t, velocity and acceleration depend on the lead vehicle     
Stopping: sample where and when the vehicle would stop, fix both velocity and acceleration to zero              
## 6.20.Polynomial   
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/29.jfif)  
# 7.Control
## 7.1.Introduction to Control    
### Three control strategies:     
Proportional-integrtal-derivative control (PID)      
Linear quadratic regulator (LQR)     
Model predictive control (MPC)
## 7.3.Control Pipeline     
The outputs of the controller are values for the control inputs: steering, acceleration, and brake      
## 7.4.PID Control    
https://www.youtube.com/watch?v=4Y7zG48uHRo    
## 7.5.PID Pros and Cons    
### Pros:
Simple
### Cons:
Not sufficient for really complex problems    
Need to apply different PID controllers for steering and acceleration which means it's hard to combine a latitudinal and longitudinal control        
Depend on real-time error measurement which means it will probably fail when it subject to measurement delays              
## 7.6.Linear Quadratic Regulator
https://github.com/ApolloAuto/apollo/blob/master/modules/common/math/linear_quadratic_regulator.cc           
https://python-control.readthedocs.io/en/latest/generated/control.lqr.html         
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/30.jfif)  
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/31.jfif)  
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/32.jfif)  
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/33.jfif)  
## 7.7.Model Predictive Control    
### Three steps of MPC:     
Build a model of the vehicle     
Use an optimization engine to calculate control inputs over a finite time horizon     
Implement the first set of control inputs         
## 7.8.Time Horizon and Vehicle Model    
### Define a vehicle model    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/34.jfif)      
### Decide how far into the future we want MPC to look        
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/35.jfif)  
### Send the model to an optimization engine that searches for the best control inputs     
## 7.9.Optimization for MPC      
The model and constraints and cost function are combined together and solve as an optimization problem    
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/35.jfif)      
## 7.10.MPC Pros and Cons     
### Pros:    
Take the vehicle model into consideration, so more accurate than PID control    
Work with different cost functions, so can optimize different costs in different situations        
### Cons:   
Complex, slower, and harder to implement than PID control     
# 8.Congratulations
## 8.1.Congratulations from the Team
## 8.2.Sebastian's Talk
## 8.3.Self-Driving Car Engineer Nanodegree Program Project Demos

