**Notice: This document applies to WheelPicker v1.2.0+. Please migrate to the latest version for Jetpack Compose support and Kotlin optimizations.**

# Integration
WheelPicker is now published on Maven Central with a new Group ID.

### Gradle (Kotlin DSL)
```kotlin
implementation("dev.aige.pub:WheelPicker:1.2.0")
```

### Gradle (Groovy)
```groovy
implementation 'dev.aige.pub:WheelPicker:1.2.0'
```

### Maven
```xml
<dependency>
  <groupId>dev.aige.pub</groupId>
  <artifactId>WheelPicker</artifactId>
  <version>1.2.0</version>
  <type>pom</type>
</dependency>
```

---

# Jetpack Compose Support (New in v1.2.0)
WheelPicker now provides native support for Jetpack Compose.

```kotlin
import com.aigestudio.wheelpicker.compose.WheelPicker

@Composable
fun WheelPickerExample() {
    // 1. Prepare data
    val data = (1..100).map { "Item $it" }

    // 2. Use the Composable
    WheelPicker(
        data = data,
        modifier = Modifier.size(100.dp, 200.dp),
        selectedItemPosition = 5,
        visibleItemCount = 7,
        itemTextSize = 18.sp,
        itemTextColor = Color.Gray,
        selectedItemTextColor = Color.Black,
        onItemSelected = { index, item ->
            println("Selected: $item at index $index")
        }
    )
}
```

---

# Classic View System (XML & Java/Kotlin)

## XML Attributes Overview
* `wheel_data`: Reference to a string array resource.
* `wheel_selected_item_position`: Index of the initially selected item.
* `wheel_item_text_size`: Size of the item text.
* `wheel_item_text_color`: Color of unselected items.
* `wheel_selected_item_text_color`: Color of the selected item.
* `wheel_same_width`: Whether all items should have the same width.
* `wheel_maximum_width_text`: Text used to calculate the maximum width.
* `wheel_visible_item_count`: Number of visible items (must be odd).
* `wheel_item_space`: Vertical space between items.
* `wheel_cyclic`: Whether the data repeats cyclically.
* `wheel_indicator`: Show/hide the selection indicator.
* `wheel_indicator_color`: Color of the indicator.
* `wheel_indicator_size`: Thickness of the indicator lines.
* `wheel_curtain`: Show/hide the central curtain/highlight.
* `wheel_curtain_color`: Color of the curtain.
* `wheel_atmospheric`: Enable atmospheric effect (transparency fade).
* `wheel_curved`: Enable 3D curved effect.
* `wheel_item_align`: Alignment of items (center, left, right).

## Basic Usage

### 1. In XML Layout
```xml
<com.aigestudio.wheelpicker.WheelPicker
    android:id="@+id/wheelPicker"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:wheel_visible_item_count="7"
    app:wheel_curved="true" />
```

### 2. In Kotlin/Java

**Kotlin:**
```kotlin
val wheelPicker = findViewById<WheelPicker>(R.id.wheelPicker)
wheelPicker.data = listOf("A", "B", "C", "D")
wheelPicker.setOnItemSelectedListener { picker, data, position ->
    println("Selected: $data")
}
```

**Java:**
```java
WheelPicker wheelPicker = findViewById(R.id.wheelPicker);
List<String> data = new ArrayList<>();
data.add("A");
data.add("B");
wheelPicker.setData(data);
wheelPicker.setOnItemSelectedListener(new WheelPicker.OnItemSelectedListener() {
    @Override
    public void onItemSelected(WheelPicker picker, Object data, int position) {
        System.out.println("Selected: " + data);
    }
});
```

## Methods Overview
For v1.2.0, getters and setters have been converted to Kotlin Properties where possible, but Java getters/setters remain fully supported.

* `data` / `setData(List)`
* `selectedItemPosition` / `setSelectedItemPosition(int)`
* `visibleItemCount` / `setVisibleItemCount(int)`
* `isCyclic` / `setCyclic(boolean)`
* `indicator` / `setIndicator(boolean)`
* `curtain` / `setCurtain(boolean)`
* `atmospheric` / `setAtmospheric(boolean)`
* `curved` / `setCurved(boolean)`
* `itemAlign` / `setItemAlign(int)`
* `typeface` / `setTypeface(Typeface)`
* ...and more.

**See [IWheelPicker.kt](https://github.com/AigeStudio/WheelPicker/blob/master/WheelPicker/src/main/java/com/aigestudio/wheelpicker/IWheelPicker.kt) for the full API documentation.**

## Obtaining Selection
You have two ways to get the selected item:

1.  **Listener (Recommended):** Use `setOnItemSelectedListener`. It triggers only when the scroll stops.
2.  **Direct Access:** Use `getCurrentItemPosition()` or `getData()`. Note: Calling this while scrolling returns the *last stable* position.

---

# Widgets
WheelPicker includes ready-to-use widgets for common scenarios:
* `WheelDatePicker` (Date selection)
* `WheelYearPicker`
* `WheelMonthPicker`
* `WheelDayPicker`
* `WheelAreaPicker` (Chinese administrative regions)

```xml
<com.aigestudio.wheelpicker.widgets.WheelDatePicker
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```
