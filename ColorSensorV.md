# ColorSensorV
_No, I don't know why there's a "V" at the end._

### void `init(HardwareMap hardwareMap)`
Initializes the color sensor and stuff. This will also start the sampling loop, so you won't need to call `switchSampling(true)` after it. **You will need to pass the hardwareMap if you don't want any errors**

### void `switchSampling(boolean state)`
Turns the sampling loop on or off. `true` will turn it on; `false` will turn it off. If the loop is off, values will not update!

### string `getHexCode()`
Returns the #RRGGBBAA hex code.

### int `getColorInt()` 
Returns the Android color integer.

### boolean `isGold()`
Will return a bool representing whether the color sensor is currently looking at a Gold Mineral. (Values may need to be fine-tuned)


### Example

```java
ColorSensorV colorSensor = new ColorSensorV();

void init() {
    colorSensor.init(hardwareMap);
    while(true) {
        telemetry.addData("Color", colorSensor.getHexCode());
        telemetry.update();
    }
}
```