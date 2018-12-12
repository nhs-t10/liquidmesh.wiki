# Turning

### `setDestination(float degrees)`
Sets the destination, in degrees from the OpMode start, that the robot will turn. 

**e.g.**
```
//OpMode Starts
//(whatever angle the robot starts in will be 0deg)

//Sets the ending angle of the current turn to 90deg
Turning.setDestination(90f);
```

### `update()`
The main method; needs to be called in a loop. Need to call `setDestination` first, to set up turn. Will turn the robot until it reaches the end, at which point it will stop. 

**e.g.**

```
//loop method in OpMode
public void loop() {
    //turn 1 right angle left from the origin
    Turning.setDestination(90);
    //setDestination can be called multiple times without any negative effects
    //Don't worry about where imu comes from-- I myself am not sure, just ask Paul if it's throwing errors
    Turning.update(imu);
    
}
```