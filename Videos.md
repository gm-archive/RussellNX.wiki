# Videos

Yes, in GMS2 Switch Runner you can play videos!
I'm going to explain some functions and how to use them

## video_open(fname)
Opens a video file, just like `ini_open` but instead of giving a path to ini file, you give a path to your video file.

It's recommended that your video file is added to the Included Files.

## video_set_volume(vol)
Sets a volume for current open video file, takes a number between 0 to 1 just like GM:S audio gain functions.

## video_draw()
Draws current video frame, no idea to what position but I guess it does.

## video_close()
Closes current video and unloads it from memory.

Here's the example code:
```
/// @desc Create Event: Load video

video_open("jmj.mp4");
//jmj.mp4 is a video that was added to Included Files.

video_set_volume(0.8);
//sets current video's volume to 0.8 to make it a little bit quieter.

alarm[0] = ((4 * 60) + 3)+1) * room_speed;
//this video's length is 4:03, I add an additional second just in case.
```

This code opens a video and sets it's volume.

As far as I know, there's no way to check position of your video. So I just add an alarm clock.

And to draw it you simply do:
```
/// @desc DrawGUI Event: Draw video
video_draw();
```

Then in alarm event,
```
/// @desc Alarm0 Event: free video
video_close();
show_debug_message("Video freed!");
```

That's it, not much information is available for now.
Also, the video must be in mp4 H.264/265 format.

Have a nice day!