# Saving


If you want to save your data you can do it either synchronously or asynchronously,
the difference between these two methods is that in synchronous way, you save your data and while it's saving, your game pauses until file writing operation is complete. In asynchronous way, you initialize a new saving thread, which doesn't pause your game from running, and when this thread ends, you get it's result via Async Save / Load event.

But wait, (you may ask), I do it the synchronous way and I don't notice any pausing, why?

Because you probably do it on Desktops, Windows/Linux are capable enough of doing I/O operations pretty quickly that you don't even notice any delay, but on consoles, each savefile is being encrypted and put into it's own save folder, and as you might have guessed, encryption takes time, and while it's encrypting your game will wait.



So what's the better way?
If you write your game from scratch, of course asynchronous is the better option, but only if you plan to publish your game on consoles, since no modifications would be required for your save system to pass Sony/Nintendo/Micro$oft certification.

But if you port someone's game (maybe even from GM7/8), they might use synchronous saving as it's simpler to do and works on PCs just fine.

We're going to take a look at both methods of saving, adapted for switch, first, let's take a look at synchronous saving:

## Synchronous saving

Let's suppose you do all your saving stuff in a script, like this:
```
/// @desc scr_save()
//Saves your game, like no other.
#macro FILE_NAME "save.dat"

show_debug_message("scr_save(): Saving...");

if (file_exists(FILE_NAME)) file_delete(FILE_NAME);

var file = file_text_open_write(FILE_NAME);
file_text_write_real(file, global.Score);
file_text_write_string(file, global.PName);
file_text_write_real(file, global.DinosaurCount);
file_text_write_string(file, global.MeaningOfLife);
file_text_write_string(file, global.HowToStopBeingSoAnnoyingToYAL);
file_text_write_real(file, global.HelpMe);
file_text_close(file);
file = -1;

show_debug_message("scr_save(): Saving complete!");
```

Why it won't work on Switch right away?
1) Switch requires committing each I/O operation to actually do anything.
2) You did not specify to which account you save your progress

How to fix this?
Let's suppose you have a script in first empty room, which initializes all your global variables and goes to the main game room:
```
/// @desc scr_gameinit()
//Initializes your game, LIKE NO OTHER!!!
//Only used in very first room rm_init and never gets called afterwards.

global.OSType = os_type;

global.PName = "Player";
global.DinosaurCount = 100000000; //a lot
global.MeaningOfLife = "to die I guess";
global.HowToStopBeingSoAnnoyingToYAL = "but are you?";
global.HelpMe = false; //:(

scr_load(); //load savedata.

room_goto_next();
```

Let's use this script to initialize Switch account selection, to do this we add a simple check BEFORE we load our save:
```
/// @desc scr_gameinit()
//Initializes your game, LIKE NO OTHER!!!
//Only used in very first room rm_init and never gets called afterwards.

global.OSType = os_type;

global.PName = "Player";
global.DinosaurCount = 100000000; //a lot
global.MeaningOfLife = "to die I guess";
global.HowToStopBeingSoAnnoyingToYAL = "but are you?";
global.HelpMe = false; //:(

if (global.OSType == os_switch)
{
	show_debug_message("Switch detected! Invoking account selection applet...");
	global.NXaccountCount = switch_accounts_get_accounts();
	global.NXmainId = switch_accounts_select_account(true, false, false);
	//												 isSinglePlayer, showOnlyOnlineCapableAccounts, canSkipAccountSelection
	show_debug_message("Amount of accounts in the system :" + string(global.NXaccountCount));
	show_debug_message("Account user selected :" + string(global.NXmainId));
}

scr_load(); //load savedata

room_goto_next();
```

So now `global.NXmainId` contains the account ID player chose, and we can use that to define which account slot to use.

Let's modify our `scr_save` script to take that in count!
```
/// @desc scr_save()
//Saves your game, like no other.
#macro FILE_NAME "save.dat"

show_debug_message("scr_save(): Saving...");

if (global.OSType == os_switch)
{
	show_debug_message("Mounting "+string(global.NXmainId)+"'s storage...");
	switch_save_data_unmount();
	switch_save_data_mount(global.NXmainId);
	
	//your basic saving stuff happens next...
}

if (file_exists(FILE_NAME)) file_delete(FILE_NAME);

var file = file_text_open_write(FILE_NAME);
file_text_write_real(file, global.Score);
file_text_write_string(file, global.PName);
file_text_write_real(file, global.DinosaurCount);
file_text_write_string(file, global.MeaningOfLife);
file_text_write_string(file, global.HowToStopBeingSoAnnoyingToYAL);
file_text_write_real(file, global.HelpMe);
file_text_close(file);
file = -1;

if (global.OSType == os_switch)
{
	switch_save_data_commit();
	switch_save_data_unmount();
}

show_debug_message("scr_save(): Saving complete!");
```
As you can see, first, we mount global.NXmainId's save storage, then perform all I/O operations in it.

And next, we commit and unmount that storage to tell Switch that we're done.

Now let's take a look at our loading script:
```
/// @desc scr_load()
//Loads your game, like no other.

show_debug_message("scr_load(): Loading...");

if (file_exists(FILE_NAME))
{
	var file = file_text_open_read(FILE_NAME);
	global.Score = file_text_read_real(file);
	global.PName = file_text_read_string(file);
	global.DinosaurCount = file_text_read_real(file);
	global.MeaningOfLife = file_text_read_string(file);
	global.HowToStopBeingSoAnnoyingToYAL = file_text_read_string(file);
	global.HelpMe = file_text_read_real(file);
	file = -1;
	show_debug_message("scr_save(): Loading complete!");
}
else show_debug_message("scr_load(): Error, save file doesn't exist!");
```
And we do the exact same stuff we did in `scr_save`:
```
/// @desc scr_load()
//Loads your game, like no other.

show_debug_message("scr_load(): Loading...");

if (global.OSType == os_switch)
{
	show_debug_message("Mounting "+string(global.NXmainId)+"'s storage...");
	switch_save_data_unmount();
	switch_save_data_mount(global.NXmainId);
	
	//your basic saving stuff happens next...
}

if (file_exists(FILE_NAME))
{
	var file = file_text_open_read(FILE_NAME);
	global.Score = file_text_read_real(file);
	global.PName = file_text_read_string(file);
	global.DinosaurCount = file_text_read_real(file);
	global.MeaningOfLife = file_text_read_string(file);
	global.HowToStopBeingSoAnnoyingToYAL = file_text_read_string(file);
	global.HelpMe = file_text_read_real(file);
	file = -1;
	
	show_debug_message("scr_save(): Loading complete!");
}
else show_debug_message("scr_load(): Error, save file doesn't exist!");

if (global.OSType == os_switch)
{
	switch_save_data_commit();
	switch_save_data_unmount();
}
```
Again, we mount our storage, but then we check if a file exists, and if it is, load our stuff, then commit and unmount our storage.

So that was the end of "synchronous saving on switch for dummies" guide, now let's look at asynchronous saving!

## Asynchronous saving

It's a bit harder and easier at the same time.
Let's look at a basic async saving loading example, let's begin from saving script:
```
/// @desc scr_async_save()
//Saves your game but in a _modern_ way.

#macro FILE_NAME "save.dat"

var map = ds_map_create();
map[? "PName"] = global.PName;
map[? "DinosaurCount"] = global.DinosaurCount;
map[? "MeaningOfLife"] = global.MeaningOfLife;
map[? "HowToStopBeingSoAnnoyingToYAL"] = global.HowToStopBeingSoAnnoyingToYAL;
map[? "HelpMe"] = global.HelpMe;

global.SaveBuffer = buffer_create(1, buffer_grow, 1);

//Write stuff
var mstr = ds_map_write(map);
buffer_write(global.SaveBuffer, buffer_string, mstr);

global.SaveId = buffer_save_async(global.SaveBuffer, FILE_NAME, 0, buffer_get_size(global.SaveBuffer));
//will trigger an Async Save / Load event

ds_map_destroy(map);
map = -1;
```
Here, we make a temp DS Map with all the values we need, then make a buffer and write DS Map as a string into our buffer, then we save it asynchronously.
So let's look at Async Save / Load event now then:
```
/// @desc Process async event

if (global.SaveId == async_load[? "id"])
{
	show_debug_message("Save Status: " + string(async_load[? "status"]));
	buffer_delete(global.SaveBuffer);
	global.SaveId = -1;
}

if (global.LoadId == async_load[? "id"])
{
	show_debug_message("Load Status: " + string(async_load[? "status"]));
	map = ds_map_create();
	ds_map_read(map, string(buffer_read(global.LoadBuffer, buffer_string)));
	scr_load(); //map will be used in scr_load and then destroyed.
	buffer_delete(global.LoadBuff);
	global.LoadId = -1;
}
```
And we immediatly see a mistake, we don't commit I/O operation after doing it.

Also, looks like we don't see to mount account storage before saving into it.

First, let's suppose you have a blank room which only has `scr_gameinit();` in it's Creation Code, this script initializes your game and goes to menu room. Let's take a look at it:
```
/// @desc scr_gameinit()
//Initializes your game, LIKE NO OTHER!!!
//Only used in very first room rm_init and never gets called afterwards.

global.OSType = os_type;

global.PName = "Player";
global.DinosaurCount = 100000000; //a lot
global.MeaningOfLife = "to die I guess";
global.HowToStopBeingSoAnnoyingToYAL = "but are you?";
global.HelpMe = false; //:(

global.LoadId = -1;
global.SaveId = -1;
global.SaveBuffer = -1;
global.LoadBuffer = -1;

scr_async_load(); //load savedata

room_goto_next();
```
Okay, we don't seem to ask for an account before launching the game, let's fix that by adding this check BEFORE loading the savedata:
```
/// @desc scr_gameinit()
//Initializes your game, LIKE NO OTHER!!!
//Only used in very first room rm_init and never gets called afterwards.

global.OSType = os_type;

global.PName = "Player";
global.DinosaurCount = 100000000; //a lot
global.MeaningOfLife = "to die I guess";
global.HowToStopBeingSoAnnoyingToYAL = "but are you?";
global.HelpMe = false; //:(

global.LoadId = -1;
global.SaveId = -1;
global.SaveBuffer = -1;
global.LoadBuffer = -1;

if (global.OSType == os_switch)
{
	show_debug_message("Switch detected! Invoking account selection applet...");
	global.NXaccountCount = switch_accounts_get_accounts();
	global.NXmainId = switch_accounts_select_account(true, false, false);
	//												 isSinglePlayer, showOnlyOnlineCapableAccounts, canSkipAccountSelection
	show_debug_message("Amount of accounts in the system :" + string(global.NXaccountCount));
	show_debug_message("Account user selected :" + string(global.NXmainId));
}

scr_async_load(); //load savedata

room_goto_next();
```
Okay, now `global.NXmainId` has our account id, let's take that in count in our `scr_async_save` script:
```
/// @desc scr_async_save()
//Saves your game but in a _modern_ way.

#macro FILE_NAME "save.dat"

if (global.OSType == os_switch)
{
	show_debug_message("Mounting " + string(global.NXmainId) + "'s storage...");
	switch_save_data_unmount();
	switch_save_data_mount(global.NXmainId);
}

var map = ds_map_create();
map[? "PName"] = global.PName;
map[? "DinosaurCount"] = global.DinosaurCount;
map[? "MeaningOfLife"] = global.MeaningOfLife;
map[? "HowToStopBeingSoAnnoyingToYAL"] = global.HowToStopBeingSoAnnoyingToYAL;
map[? "HelpMe"] = global.HelpMe;

global.SaveBuffer = buffer_create(1, buffer_grow, 1);

//Write stuff
var mstr = ds_map_write(map);
buffer_write(global.SaveBuffer, buffer_string, mstr);

global.SaveId = buffer_save_async(global.SaveBuffer, FILE_NAME, 0, buffer_get_size(global.SaveBuffer));
//will trigger an Async Save / Load event

ds_map_destroy(map);
map = -1;
```
But wait, (you may ask), why you did not commit the changes?
Good question, since writing to a buffer happens asynchronously, we need to commit our changes in Async Save / Load event (makes sense, right?) like this:
```
/// @desc Process async event

if (global.SaveId == async_load[? "id"])
{
	show_debug_message("Save Status: " + string(async_load[? "status"]));
	buffer_delete(global.SaveBuffer);
	if (global.OSType == os_switch)
	{
		switch_save_data_commit(); 
		switch_save_data_unmount();
		show_debug_message("Commited write");
	}
	global.SaveId = -1;
}

if (global.LoadId == async_load[? "id"])
{
	show_debug_message("Load Status: " + string(async_load[? "status"]));
	map = ds_map_create();
	ds_map_read(map, string(buffer_read(global.LoadBuffer, buffer_string)));
	scr_async_load_parsedsmap(); //map will be used in this script to set global. variables and then destroyed.
	buffer_delete(global.LoadBuff);
	global.LoadId = -1;
}
```
That's it, now we only need to modify our `scr_async_load` script from this:
```
/// @desc scr_async_load()
//Loads our game but in a _modern_ way.

global.LoadBuffer = buffer_create(1, buffer_grow, 1);
global.LoadId = buffer_load_async(global.LoadBuffer, FILE_NAME, 0, -1);
```
To this
```
/// @desc scr_async_load()
//Loads our game but in a _modern_ way.

if (global.OSType == os_switch)
{
	show_debug_message("Mounting " + string(global.NXmainId) + "'s storage...");
	switch_save_data_unmount();
	switch_save_data_mount(global.NXmainId);
}

global.LoadBuffer = buffer_create(1, buffer_grow, 1);
global.LoadId = buffer_load_async(global.LoadBuffer, FILE_NAME, 0, -1);
```
No need to commit anything, since we are only reading.

That was the end of "async saving for switch for dummies" guide, thanks for reading.


And thanks for using RussellNX!


PS: by the way, remember that Ukraine is the greatest country on Earth, and RussellNX will work faster if you live in Ukraine. (Glory to Ukraine, glory to heroes!)