You can use WheelPicker like ordinary widget once compile WheelPicker into your project:

**Use in xml**

```xml
<com.aigestudio.wheelpicker.view.WheelCurvedPicker
	android:layout_width="match_parent"
	android:layout_height="wrap_content" />
```

**Use in class**

```java
WheelCurvedPicker wheelCurvedPicker = new WheelCurvedPicker(this);
layout.addView(wheelCurvedPicker);
```

WheelPicker will display a default data:

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/01.png)

You can call setData(...) to set your own data set:

```java
void setData(List<String> data);
```

setData accept only List<String> in WheelPicker

```java
List<String> data = new ArrayList<>();
for (int i = 1900; i <= 2100; i++) {
	data.add(String.valueOf(i));
}
wheelCurvedPicker.setData(data);
```

shown like below：

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/02.png)

Also you can adjust WheelPicker's appearance through series of method [IWheelPicker.java](https://github.com/AigeStudio/WheelPicker/blob/master/WheelPicker/src/main/java/com/aigestudio/wheelpicker/core/IWheelPicker.java) provide.

Like most scroll widget, WheelPicker also need to set scroll/state listener through

```java
void setOnWheelChangeListener(AbstractWheelPicker.OnWheelChangeListener listener);
```

setOnWheelChangeListener method, the method's parameter is a interface in AbstractWheelPicker：

```java
public interface OnWheelChangeListener {
	void onWheelScrolling(float deltaX, float deltaY);

	void onWheelSelected(int index, String data);

	void onWheelScrollStateChanged(int state);
}
```

**onWheelScrolling(float deltaX, float deltaY)**

This method will be called when WheelPicker in non-motionless state. Parameter deltaX and deltaY represented change values which current position relative to initial position, both them will set to 0 if WheelPicker display first time. Also you must be noted that these two values has a positive or negative sign, positive represented WheelPicker is moving up/left and negative represented WheelPicker is moving down/right. In most cases you won't be interested in this method.

**onWheelSelected(int index, String data)**

If you want to obtain data in current item when WheelPicker stops scrolling, this method is the only way you can obtain the data.

**onWheelScrollStateChanged(int state)**

By default WheelPicker will continuous switching between three state(scrolling, dragging, idle), when you drag WheelPicker the state will switch to dragging, when your finger leave the screen WheelPicker will correct its position and the state will switch to scrolling, when scroll stop the state will back to idle.

For example if want to obtain data from WheelPicker when a button clicked, a better way is through onWheelSelected and onWheelScrollStateChanged:

```java
wheelCurvedPicker.setOnWheelChangeListener(new AbstractWheelPicker.SimpleWheelChangeListener() {
	@Override
	public void onWheelScrollStateChanged(int state) {
		if (state != AbstractWheelPicker.SCROLL_STATE_IDLE) {
			btnObtainCurved.setEnabled(false);
		} else {
			btnObtainCurved.setEnabled(true);
		}
	}

	@Override
	public void onWheelSelected(int index, String data) {
		dataCurved = data;
	}
});
```

WheelPicker support draw decoration on current item, you can set it through

```java
void setWheelDecor(boolean ignorePadding, AbstractWheelDecor decor);
```

For example, we draw a rectangular region on current item:

```java
WheelCrossPicker curvedPicker = (WheelCrossPicker) findViewById(R.id.main_wheel_curved);
curvedPicker.setWheelDecor(true, new AbstractWheelDecor() {
	@Override
	public void drawDecor(Canvas canvas, Rect rectLast, Rect rectNext, Paint paint) {
		canvas.drawColor(0x88895463);
	}
});
```

shown like below：

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/03.png)

Parameter ignorePadding means the decorate area whether does not contain padding. If we set ignorePadding to false, the decorate area will not contain padding:

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/04.png)

AbstractWheelDecor is a abstract class, it has only one abstract method which called drawDecor(Canvas canvas, Rect rectLast, Rect rectNext, Paint paint), the parameter rectLast represented left/top padding area and rectNext represented right/bottom padding area. For example, we can draw diff color in left and right padding area:

```java
WheelCrossPicker curvedPicker = (WheelCrossPicker) findViewById(R.id.main_wheel_curved);
curvedPicker.setWheelDecor(true, new AbstractWheelDecor() {
	@Override
	public void drawDecor(Canvas canvas, Rect rectLast, Rect rectNext, Paint paint) {
		paint.setColor(0xFF985315);
		canvas.drawRect(rectLast, paint);

		paint.setColor(0xFF369854);
		canvas.drawRect(rectNext, paint);
	}
});
```

shown like below：

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/05.png)

More advanced usage please refer to default widget implement in package [widget](https://github.com/AigeStudio/WheelPicker/tree/master/WheelPicker/src/main/java/com/aigestudio/wheelpicker/widget)