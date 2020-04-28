# Handling gamepad input on Nintendo Switch

To get input from Nintendo Switch you use `gamepad_` functions, but if you just use them, you won't get any input.
Becuase on Nintendo Switch joycons are need to be initialized properly before using.
And this guide is going to tell how to initialize them, and how to react to joycons' removal/connection.

Let's begin!

First, you must understand which "style" your game needs, on Nintendo Switch there are multiple "joycon styles" GMS2 supports, I'm going to explain them. (list taken from `.\switch\fnames` from 2.2.3 runtime)

### switch_controller_pro_controller
Self-explanatory. One or more Pro Controllers are connected to your Switch.

![](https://i.imgur.com/O5eACtK.png)

### switch_controller_handheld
Again, simple. **Both** joycons are physically connected to your Switch.

![](https://i.imgur.com/WUyUr3A.png)

### switch_controller_joycon_left
Only one left joycon is connected to your Switch.

![](https://i.imgur.com/j2MmPC6.png)

### switch_controller_joycon_right
Only one right joycon is connected to your Switch.

![](https://i.imgur.com/pGqEGSy.png)

### switch_controller_joycon_dual
Both joycons are wirelessly (not physically) connected to your Switch.

![](https://i.imgur.com/gzQynCC.png)

Okay, styles explained, but that's not all, you also need to specify hold style for your joycons.

You need to do this only if you use any of `switch_controller_joycon_` styles, if you only use `switch_controller_pro_controller` style which is weird, then it's not required.

### switch_controller_joycon_holdtype_horizontal
Joycons are being held horizontally like this:


![](https://i.imgur.com/kJdDwc6.png)

### switch_controller_joycon_holdtype_vertical
Joycons are being held vertically like this (they may or may not be physically connected to the Switch):


![](https://i.imgur.com/OkhLcYd.png)

And that's not all, you also need to specify if your game is singleplayer only or not,
to do this, you use the `switch_controller_support_set_singleplayer_only` function which takes a boolean (`true` or `false`). `true` means your game is singleplayer only, `false` means your game isn't.

After you've came up with joycon style, holding type, and singleplayerability, let's write some code!

For joycon handling you need a separate object, put it in first room, make it Persistent and uncheck "Visible" (because why would you even need to draw something in it?)

Then open it's Create event and type this:
```
/// @description Initialize Controller Applet

var styles = switch_controller_handheld | switch_controller_pro_controller;
//accept only physically connected joycons and a pro controller.

switch_controller_set_supported_styles( styles );
switch_controller_joycon_set_holdtype(switch_controller_joycon_holdtype_horizontal);

// Ensure that the handheld joycon style requires both joy-cons connected to be active.
switch_controller_set_handheld_activation_mode(switch_controller_handheld_activation_dual);

switch_controller_support_set_defaults();
switch_controller_support_set_singleplayer_only(true);
switch_controller_support_show(); //show the applet
```

If you want to use multiple Joycon styles (which you likely will), you OR them together using `|`, (if you don't know what is bitwise OR, google is your friend).

If anything went well, code from this object should be executed before anything in your game happens, and you should see this screen prompting you to insert joycons just as you requested by setting up styles and holding mode.

![](https://i.imgur.com/DhHu9FZ.png)

After you connected your joycons properly, controller applet will close and your game will continue, but that's not all, since we did not set up gamepad id, as you know `gamepad_` functions take gamepad id and axis/buttons/etc.

To get this gamepad id we need to create Async System event (in your joycon object) and paste this:
```
/// @description Get Controller ID from System
var type = async_load[? "event_type"];
var pad_index = async_load[? "pad_index"];

// Please read 3) in a section below before copy&pasting this code.

switch (type)
{
	case "gamepad discovered":
	{
		global.GP_ID = pad_index;
		gamepad_set_axis_deadzone(global.GP_ID,0.2);
		break;
	}
	
	case "gamepad lost":
	{
		// Switch guidelines say that here you should pause your game
                // and display a little pop-up that waits for a controller.
                // so we do *nothing here*
		break;
	}
	default: break;
}
```

Then you use `global.GP_ID` variable as a first argument in `gamepad_` functions.

But there are some Switch-specific things which can't be solved by a simple line of code:
1) on Switch A/B and X/Y are swapped, you might want to take that in count.
2) when using Dual Joycon style you might get two Async System events, one reported left joycon, and other reported right joycon. And since right joycon was the last, only right joycon may work, make a check to take that in count too.
3) sometimes when connecting Dual Joycons they come as *two* connection events, make a check or something to check if a gamepad was connected or disconnected twice.

And that's it!

Happy RussellNXing...