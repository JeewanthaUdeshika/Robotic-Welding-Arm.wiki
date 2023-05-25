Here, the robotic arm is developed in a virtual environment that is CoppeliaSim simulator. For the 
programming of the robot arm, python is used and OpenCV’s Python library is used to process images.

## State Space, Configuration Space, Action Space
Here, ABB IRB 4600 built-in robotic arm is used. The ABB IRB 4600 robot has 6 degrees of freedom, so its state space is 6-dimensional. The state of the robot can be represented by a vector of 6 real numbers, corresponding to the joint angles. The configuration space of the robot is the set of all possible joint angles that the robot can take. The configuration space is a 6-dimensional manifold. The action space of the robot is the set of all possible torques that can be applied to the robot's joints. The action space is 6-dimensional.

The state space of the ABB IRB 4600 robot is a 6-dimensional vector. The first three elements of the vector correspond to the joint angles of the first three joints, the next three elements correspond to the joint angles of the next three joints, and the last element corresponds to the joint angle of the last joint.

The configuration space of the ABB IRB 4600 robot is a 6-dimensional manifold. The manifold is the set of all possible joint angles that the robot can take. The manifold is not a simple Euclidean space, because the joint angles are not independent of each other. For example, if the joint angle of one joint is increased, the joint angles of the other joints may also need to be increased in order to keep the robot in a collision-free configuration.

The action space of the ABB IRB 4600 robot is a 6-dimensional vector. The elements of the vector correspond to the torques that can be applied to the robot's joints. The torques can be used to move the robot to a new configuration.

## Algorithm for vision sensor
First, place the robot arm tip 0.08m above the surface of the object and capture the image. Then get the grayscale of the image and scan the image pixel by pixel and get the black, grey and white rates of the image. If 50% of the image is white and the other half is grey the welding seam is found because the two objects that should be welded are in two different colours. A specific percentage of black colour is defined to detect the stopping point of welding in the code.

## Algorithm for motion and movement
The object should be in a specific place near the robot arm. Then the initial point should be the point on the y-axis of the object. First, the robot arm moves through the y-axis till the object is found on the proximity sensor. If the object is found, the image is captured and processed as above. If it is the welding seam, start the welding and move left while welding point by point till the end of the welding seam is found. If it is the end of the welding seam, return to the starting point of the welding and move right while welding point by point till the right end of the welding seam. After welding the whole seam, return the robot arm tip to the initial position

_Note: All the explanations of the codes are in the code itself as comments_