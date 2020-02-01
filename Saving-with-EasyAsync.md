# Saving with EasyAsync

This page is dedicated to https://nkrapivindev.itch.io/easyasync

And technically this is EasyAsync's documentation lul.

### How to install EasyAsync into your game:

1) Import into your project
2) Replace `ini_open` with `eas_ini_open`
   Replace `ini_close` with `eas_ini_close`
   Replace `file_` with `eas_file_` (!not all functions are implemented!)


   Also, if you want to read something from program's directory, don't use `eas_` functions,
   as far as I know, reading stuff from program's directory synchronous way is allowed just fine.
   (especially when you do this at the Create/Game Start event, so it's just showing a black screen and you can't see if it freezes or not)
3) Make an `Async Save / Load` event in a persistent object, and paste `eas_perform_async();`
4) In the same persistent object in Game Start or Create (depends on your game) paste `eas_init(); eas_load();`
5) Tweak `eas_define_group()` to your needs.
6) IF YOU USE THIS EXTENSION IN GAMEMAKER STUDIO 2, FOR SWITCH, ADD `switch_save_data_commit();` IN SCRIPT `eas_perform_async();` in `case "f":` after `global._eas_buf = NULL;` THIS IS IMPORTANT!!!

That should technically do the thing, but some tweaking may be required.

## Special EasyAsync functions

### eas_init()
Initializes the extension, makes some variables that are prefixed with `_eas_`.

### eas_load()
Loads the DS Map File asynchronously

### eas_flush()
Actually saves contents of your files to the disk. Call this when you're sure you want to commit the changes.

### eas_perform_async()
Only used in Async Save / Load event. Does the async handling.

### eas_define_group()
Contains definitions for a buffer group, please tweak them to your needs!


Other functions are just wrappers for regular ini_ file_ functions and aren't really interesting.


Credits:

me a neko(!) - meow.


yal (dino-shaped one) - telling how file_bin_ stuff works.