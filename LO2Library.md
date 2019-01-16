This describes the methods that our library class has.

## `String speedBar(double percent, int resolution)`
`speedBar` will give you a ASCII-art (used lightly; it contains Unicode characters) loading bar. It can be used very generally; as a loading bar, as a throttle percentage (its original use), or a battery meter.

### **Arguments**
 `percent`
 This is a double representing how full the bar will be; a value of 1 will cause the bar to be full, and 0 will cause it to be empty. For example, if you want the bar to be 80% full, you would use `speedBar(0.8, 10)`.

 `resolution`
 An integer which describes how long the *content* of the bar will be. This does not include the brackets on either side. It is recommended that this is at least 10.
### **Example**
```java
String halfwayDone = LO2Library.speedBar(0.5,10);
//halfwayDone will be [████    ]
````