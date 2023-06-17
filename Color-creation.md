You can create colors either using the constructor for each colors

<details>
<summary>Kotlin</summary>

```kotlin
val color = RGBColor(1f, 0f, 1f, 1f)
val color2 = RGBColor(255, 0, 255, 1f)
```
</details>

<details>
<summary>Java</summary>

```java
class Main {
    public static void main(String[] args) {
        RGBColor color = new RGBColor(1.0f, 0.0f, 1.0f, 1.0f);
        RGBColor color2 = new RGBColor((short) 255, (short) 0, (short) 255, 1.0f);
    }
}
```
</details>

Or you can use the function `Color.fromString(string, space)` which will parse any supported string color format into a color corresponding to the provided space (if such conversion is possible), see [Supported color formats](https://github.com/MoreOwO/UltimateColorLibrary/wiki/Supported color formats) and [Supported color spaces](https://github.com/MoreOwO/UltimateColorLibrary/wiki/Supported color spaces) for more information.