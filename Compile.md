## Choice A:Compile from maven center
```gradle
compile "cn.aigestudio.wheelpicker:WheelPicker:1.0.0"
```

***

## Choice B:Imoprt .aar
Download aar from：[WheelPicker-1.0.0.aar](https://bintray.com/artifact/download/aigestudio/maven/cn/aigestudio/wheelpicker/WheelPicker/1.0.0/WheelPicker-1.0.0.aar)

***

## Choice C:Import Module
### Step 1
Import moudle WheelPicker in your project

### Step 2
Add something like below in your settings.gradle file of project:
```gradle
include ':WheelPicker'
```

Notably, in some version of gradle you need to add module with comma-separated:
```gradle
include ':YourMoudle',':WheelPicker'
```

click the "sycn now" when it appear on the top-right of IDE window

### Step 3
Add something like below in the dependencies in your build.gradle file of application module:
```gradle
compile project(':WheelPicker')
```