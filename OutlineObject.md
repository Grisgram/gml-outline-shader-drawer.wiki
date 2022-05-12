This object implements an `outline_drawer` and offers these instance variables:

![image](https://user-images.githubusercontent.com/19487451/167874850-22ba2e25-c95d-4a6d-87b7-44705dab02d4.png)

> **_NOTE:_**  For performance reasons, the **maximum strength of an outline is 10**.<br>Higher values will be ignored, and strength 10 gets drawn.

### Code

The `Create` event initializes the object based on the instance variables set and also declares a `mouse_is_over` variable that will be set in the `Mouse Enter` and `Mouse Leave` events.

```GML
outliner = new outline_drawer(0, outline_color, outline_alpha, outline_strength, outline_alpha_fading);
mouse_is_over = false;
```


The `Draw` event finally launches the outline drawing:

```GML
if (outline_on_mouse_over && mouse_is_over)
	outliner.draw_object_outline();
else
	draw_self();
	
```

You see, it is as easy as a handful lines of code to activate outlining for any of your objects. The real magic happens of course in the `outline_drawer` and the shader itself.
