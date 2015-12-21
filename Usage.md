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

Also you can adjust WheelPicker's appearance througth series of method [IWheelPicker.java](https://github.com/AigeStudio/WheelPicker/blob/master/WheelPicker/src/main/java/com/aigestudio/wheelpicker/core/IWheelPicker.java) provide.

Like most scroll widget, WheelPicker also need to set scroll/state listener througth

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

This method will be called when WheelPicker in non-motionless state. 
该方法会在WheelPicker处于非静止状态时回调，其中参数deltaX和deltaY表示当前位置相对于初始位置的变化值，如果控件初次被构造显示，那么这两个值均会返回0，同时需要注意的是该值有正负之分，正值表明当前WheelPicker正向上/左滚动，负值表明当前WheelPicker正向下/右滚动。大部分情况下，你不会对该方法感兴趣。

**onWheelSelected(int index, String data)**

如果你想获取WheelPicker滚动停止后显示在当前Item上的数据，那么该方法会是你获取该数据的唯一途径。当WheelPicker滚动停止后会回调该方法并将当前Item所处于列表的下标以及数据传给入参。

**onWheelScrollStateChanged(int state)**

默认情况下WheelPicker会在三种不同的状态（滚动中、拖拽中、闲置中）之间不断切换，当你用手指拖动WheelPicker之后其会置于拖拽状态，松开后WheelPicker会矫正自己的位置以便数据显示正常，此时其会置于滚动状态，矫正完毕后WheelPicker又会回到闲置状态。

如果你想在WheelPicker滚动后通过点击Button之类的控件获取滚动后的数据，一个比较好的实现方式是通过onWheelSelected配合onWheelScrollStateChanged方法来实现：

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

WheelPicker支持在当前Item项的区域上绘制装饰物，你可以通过

```java
void setWheelDecor(boolean ignorePadding, AbstractWheelDecor decor);
```

方法来设置装饰物对象。比如你想要在当前的Item项区域上绘制一个填充的矩形：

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

ignorePadding参数的作用和其意思一样，是否忽略掉内边距，如果我们给WheelPicker设置一个内边距并将该值设置为false，那么填充的颜色区域将不包含内边距所在的区域：

![](https://github.com/AigeStudio/WheelPicker/blob/master/Previews/wiki/04.png)

AbstractWheelDecor类是一个抽象类，其中有且仅有一个方法drawDecor(Canvas canvas, Rect rectLast, Rect rectNext, Paint paint)，该方法的头尾两个参数意义都很明确不再多说，中间的两个Rect参数，第一个rectLast表示的是左/上边距的区域大小，而第二个rectNext表示的则是右/下边距的区域大小。继续拿上面的例子来说，我们在左右边距的区域上绘制不同的颜色以作区分：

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

关于WheelPicker更多的用法可以参考[widget](https://github.com/AigeStudio/WheelPicker/tree/master/WheelPicker/src/main/java/com/aigestudio/wheelpicker/widget)包下WheelPicker提供的各类控件的实现方式，这里不在多说。