# BodyTrackingApp: A console app to track the body w/ Kinect v2

This app coded for a study which requires tracking the small body movement during a behavioral task. To analysis the data offline, the required information is saved during the task as well. The list of the information obtained from Kinect v2 and saved is as follows:

## Body Index Image
![bodyIndex](https://github.com/cigdemturan/bodyTrackingApp/blob/master/sample_bodyIndex.png)
## Depth Image
![depth](https://github.com/cigdemturan/bodyTrackingApp/blob/master/sample_depth.png)
## Joints
Also the app saves the joint points of each frame with respect to the camera space.
Each line of the .txt file:

time, x1, y1, z1, x2, y2, z2, ....