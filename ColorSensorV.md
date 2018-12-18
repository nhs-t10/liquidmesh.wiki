# ColorSensorV
_No, I don't know why there's a "V" at the end._

### `init(HardwareMap hardwareMap)`
Initializes the color sensor and stuff. This will also start the sampling loop, so you won't need to call `switchSampling(true)` after it. **You will need to pass the hardwareMap if you don't want any errors**

### `switchSampling(boolean state)`
Turns the sampling loop on or off. `true` will turn it on; `false` will turn it off. If the loop is off, values will not update!

### `getColorInt()` 
Returns the Android color integer. You can use `Integer.toString(colorInt,16)` to get the hex code from this.

### `isGold()`
Will return a `boolean` representing whether the color sensor is currently looking at a Gold Mineral. (Values may need to be fine-tuned)


### Example

```java
ColorSensorV colorSensor = new ColorSensorV();

void init() {
    colorSensor.init(hardwareMap);
    while(true) {
        telemetry.addData("Color", Integer.toString(colorSensor.getColorInt(), 16));
        telemetry.update();
    }
}
```