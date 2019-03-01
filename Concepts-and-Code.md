## Overview
Click here to see the robot in action: https://www.youtube.com/watch?v=ejevCT7rLTc&app=desktop

Our system is summarized by the following state diagram:
![run_robot_run_smach](https://user-images.githubusercontent.com/35321012/53616486-0408c300-3ba0-11e9-97d9-d7d86031d5f6.png)

Most of the states are fairly self explanatory (sleepstate, turn90, turn180 etc.) but a few warrant some explanation. The specific transitions between states are determined by a counter which is incremented each time a red line is encountered.

## Line Follow
The most important part of the line follow state is the image callback, which computes a centroid of the white part of the image. The robot then follows this centroid with the help of a PID controller

Pseudo-code:
```
Function ImageCallBack():
    image = getHSVImage()
    redImage = image.maskOutRed()
    whiteImage = image.maskOutWhite()

    whiteMoments = computeMoments(whiteImage)
    redMoments = computeMoments(redImage)

    #If red moment[m00] (the centroid is too close)
    if redMoments[m00] is too close():
        LinearX.publishSpeed(0.3)
        self.Stop = True # now we would move to the stop state


    else if whiteMoments[m00] > 0 and self.Stop = False:
        PIDController (whiteMoment) # follow the line
```

PID Pseudocode:
```
previous_error = 0
integral = 0
loop:
  error = setpoint - measured_value
  integral = integral + error * dt
  derivative = (error - previous_error) / dt
  output = Kp * error + Ki * integral + Kd * derivative
  previous_error = error
  wait(dt)
  goto loop
```

## Scan Object
This states counts the number of objects present. The Most important part of this state is again the image call back, where the number of red and green objects is determined by first masking the relevant HSV values, then using `cv2.findContours()` to return the contours of each shape. Then we use  `measure.regionprops()` to find number of blobs

## Read Shape
This state determines what shape the robot robot is looking at. The general algorithm is to mask out the green values of the image, then use the following lines of code to find the contours:
```python
ret, thresh = cv2.threshold(mask, 127, 255, 0)
m2, cnts, hierarchy = cv2.findContours(thresh,cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```
We then use our shape detector class to can the contours and return the shape (if any) it sees.

## Shape detector
Lastly, it's worth mentioning the helper class shape detector, we when given a contour, determines what shape it is through the openCV functions
```python
peri = cv2.arcLength(c, True)
approx = cv2.approxPolyDP(c, .04 * peri, True)
``` 