# Saving with EasyAsync 2

This page is dedicated to https://nkrapivindev.itch.io/easyasync

And technically this is EasyAsync's documentation lul.

#### I suggest you to backup your main game project first before importing this extension.

### How to install EasyAsync into your game:

1) Import the GMEZ into your project
2) Replace `ini_open` with `eas_ini_open`
   Replace `ini_close` with `eas_ini_close`
   Replace `file_` with `eas_file_`


   Also, if you want to read something from program's directory, don't use `eas_` functions,
   as far as I know, reading stuff from program's directory in a synchronous way is allowed just fine.
   (especially when you do this at the Create/Game Start event, so it's just showing a black screen and you can't tell if it freezes or not)

3) Import `obj_easyasync` into your game and put it in first room.
4) IF YOU USE THIS EXTENSION IN GAMEMAKER STUDIO 2, UNCOMMENT LINE `//switch_save_data_commit();` IN SCRIPT `eas_perform_async`, THIS IS IMPORTANT!!!
5) Change settings in `eas_init` script after line `//Options` to your liking.
6) If you want to debug asynchronous saving on PC, set `global.EAS_needasync` to true right after calling `eas_init()`, (look in Special EasyAsync 2 variables for more info) otherwise, EasyAsync will just call native GM functions and do practically nothing. (Please don't set `global.EAS_needasync` to `false` on consoles for obvious reasons)

That should technically do the thing, but some tweaking may be required, especially when you read something from `working_directory`. If you mean your game's save directory by `working_directory`, just remove `working_directory` part from the path, if you mean your program's directory then don't use `eas_` functions for that.



## Special EasyAsync functions

### eas_init()
Initializes the extension, makes some global variables that are prefixed with `EAS_`.

### eas_load([callback])
Loads the container file asynchronously

### eas_save([callback])
Actually saves contents of your files to the disk. Call this when you're sure you want to commit the changes.

### eas_perform_async()
Only used in Async Save / Load event in `obj_easyasync`. Does the async handling.

### eas_define_group()
Contains definitions for a buffer group, which are used by `eas_load() eas_save()` scripts.

## Special EasyAsync 2 variables

### global.EAS_needasync
Can be true or false, true if your platform requires to do saving asynchronously, false if not. Can be set manually for debugging purposes.

### global.EAS_state
Holds a value from enum `EASYASYNC_STATE` (look in `eas_init`), `IDLE` means EasyAsync does nothing for now (it's not `IDLE` only inside callback scripts), `SAVING` means a saving async event is in progress, `LOADING` means a loading async event is in progress, can be used in callback scripts to define behaviour.

## Callbacks
Scripts `eas_load()` and `eas_save()` support an optional script argument.

This argument will be executed inside an Async Save / Load event, when it's right about to end (buffers and ds maps are freed when the callback is executed).

For example `eas_load(scr_easyasync_callback)` will execute `scr_easyasync_callback` inside an Async event when the file was Loaded. You can check sample `scr_easyasync_callback` script to get more information on how to use callbacks.

Callbacks are really useful when you port existing games that read something from save directory at Game Start, you can move the code that does that into an `eas_load()` callback.

Other functions are  wrappers for regular ini_ file_ functions and aren't really interesting.


## Credits

nik the cat (me) - meow.

grossley - clapping & cool logo.

depa - Come respirare?

