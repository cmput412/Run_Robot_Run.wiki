## Execution
To run our system, all you'll need to do is first cd into the cloned directory, chmod the python script and then execute it.

```
cd Run_Robot_run
chmod u+x RunRobotRunStateMachine.py
./RunRobotRunStateMachine.py
```

## Course
The robot will now run, provided it's on an appropriate course. The robot is current programmed to run the following:

![course](https://user-images.githubusercontent.com/35321012/53614514-74f7ad00-3b97-11e9-82a0-3aa8de9dc119.PNG)

### Location 1
Here the robot will do a blob analysis to deter the number of pillars it sees and then give a number of beeps to indicate how many pillars there are.

### Location 2
Image of location 2:

![shape](https://user-images.githubusercontent.com/35321012/53614670-efc0c800-3b97-11e9-9c14-46391cd100b8.PNG)

The robot will once again count the number of objects it sees (in this case shapes) and give a corresponding number of beeps. However, it will also look for the green shape and remember which specific shape it is (circle, triangle, etc.) for later.

### Location 3 

There are three different sub-locations at location 3. Each has a red shape printed on a card, for example:

![shape2](https://user-images.githubusercontent.com/35321012/53614815-6b227980-3b98-11e9-8a09-4f95448e18bb.PNG)

If the shape matches the previous green shape, a beep is sounded. If not, the robot will continue it's search

More detail on the inner workings of our system here:
https://github.com/cmput412/Run_Robot_Run/wiki/Concepts-and-Code 



