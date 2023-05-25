## Kinematics Modelling
Kinematic modelling is an essential aspect of developing a robotic system, as it enables the determination of the robot's motion and positioning. In this project, the kinematic modelling includes the kinematics of the manipulator and the homogeneous transformation matrix.

The kinematics of the manipulator involves the study of the motion and positioning of the robot's arm. The robot arm's kinematics is determined by the number of joints it has, the type of joints, and the lengths of the links between the joints. For this project, the manipulator consists of six revolute joints, which are connected by six links.

To determine the kinematics of the manipulator, the Denavit-Hartenberg (DH) convention is used. This convention involves assigning reference frames to each joint, and the transformation between each frame is determined by the DH parameters. The DH parameters are the distance between the frames along the x-axis, the distance between the frames along the z-axis, the angle between the frames about the x-axis, and the angle between the frames about the z-axis.

Once the DH parameters are determined, the homogeneous transformation matrix can be calculated. The homogeneous transformation matrix describes the transformation between the end-effector frame and the base frame. This matrix is used to determine the position and orientation of the end-effector of the robotic arm.

The general overview of the kinematic modelling for this project involves using the DH convention to determine the kinematics of the robotic arm and calculating the homogeneous transformation matrix to describe the transformation between the end-effector frame and the base frame. This information is used to plan the motion of the robotic arm, including the trajectory planning for the welding pass and the path planning for reaching the welding joint and retracting to a safe home position. The successful implementation of kinematic modelling enables the robotic arm to perform accurate and efficient welding tasks.


## Inverse Kinematics
Inverse kinematics is the process of determining the joint angles of a robotic arm given a desired position and orientation of the end-effector. In this project, the inverse kinematics of the Coppelia Sim software is used to plan the motion of the robotic arm to reach the welding joint and complete the welding pass.

The inverse kinematics algorithm used in Coppelia Sim is based on the Levenberg-Marquardt algorithm. This algorithm uses a Jacobian matrix to determine the joint angles required to move the end-effector to a desired position and orientation.

The Jacobian matrix relates the velocity of the end-effector to the velocity of the joints, and its inverse provides the joint velocities required to achieve a given end-effector velocity. The joint angles are then updated iteratively until the desired end-effector position and orientation are achieved.

To ensure the accuracy of the inverse kinematics calculations, the joint limits and joint velocity limits are taken into account during the planning process. This prevents the robot from exceeding its physical limits, ensuring safe and efficient operation.

The successful implementation of the inverse kinematics algorithm enables the robotic arm to accurately and efficiently move to the welding joint, perform the welding pass, and retract to a safe home position. This capability significantly improves the efficiency and accuracy of welding tasks in industrial settings.

## Pseudo Code
`**Algorithm weld_object**

**Input:** clientID, visionSence, target, proximity, welding

**Output:** None

1. Connect to CoppeliaSim.
2. Get the object handles for the vision sensor, target, proximity sensor, and welding torch.
3. Move the target to the initial position.
4. Get the first image from the vision sensor.
5. If the connection to CoppeliaSim is still active:
    * Move the target down until the proximity sensor detects an object.
    * Update the initial position.
    * Find the first weld point.
    * Weld the first weld point.
    * Move the target to the left parallel to the welding seam.
    * While the end of the welding seam has not been detected:
        * Move the target down until the proximity sensor detects an object.
        * Weld the object.
        * Move the target to the left.
    * Move the target to the right parallel to the welding seam.
    * While the end of the welding seam has not been detected:
        * Move the target down until the proximity sensor detects an object.
        * Weld the object.
        * Move the target to the right.
    * Move the target to the initial position.
6. Disconnect from CoppeliaSim.
`