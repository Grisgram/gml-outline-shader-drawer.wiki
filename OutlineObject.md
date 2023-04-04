## Variable definitions
This object implements an `outline_drawer` and offers these instance variables:

![image](https://user-images.githubusercontent.com/19487451/229839363-1b0e86c5-4912-4d14-a563-5949c558c122.png)

|Variable|Default|Description|
|---|---|---|
|`draw_on_gui`|`false`|If set, the object will draw in the `Draw GUI` event instead of `Draw`|
|`outline_color`|`c_white`|The color of the outline to draw|
|`outline_alpha`|`1`|Starting alpha value of the outline|
|`outline_alpha_fading`|`true`|If set, the outline will fade to transparent and not end aprupt|
|`outline_strength`|`3`|Thickness of the outline.<br>**_NOTE:_**  For performance reasons, the **maximum strength of an outline is 10**.<br>Higher values will be ignored, and strength 10 gets drawn|
|`outline_always`|`false`|If set, the object will always be drawn outlined, no matter what.<br>Activating this, will cause the `outline_on_mouse_over` to be ignored|
|`outline_on_mouse_over`|`true`|If set, the object will only be drawn outlined, when the mouse touches it|
|`use_bbox_of_sprite`|`false`|If set, the bbox (collision mask) of the sprite will be used to determine the outline area to draw.<br>See below for detailled explanation|

### use_bbox_of_sprite
This setting needs a bit explanation. By default, the `OutlineDrawer` will use the entire frame size of the sprite to render the outline. However, this fails, when you start rotating or zooming or otherwise manipulating the sprite, because it will always consider only the "base" dimensions of the frame.

On the other hand, sometimes the bbox is not as large as the entire sprite, sometimes it is only a very small area that shall be checked for collision. Using the bbox makes no sense then, as it would outline only that small portion.

Depending on what you do with the sprite at runtime, you should turn this off or on. Roating/Zooming things should have it on. Sprites that only move, but don't rotate or zoom, should turn it off.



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
