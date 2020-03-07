# Videos

So, you want to play video files in GMS2 for Switch? Think again.... still want to do it?

Okay...

First, make an object `objVideoPlayer` and put this in it's Create Event:
```
/// @description Load videofile.
if (shaders_are_supported() && shader_is_compiled(shdVideo))
{
	doit = true;
	vol = 1;
	video_width = 1280;
	video_height = 720;
	video_sampler = shader_get_sampler_index(shdVideo, "v_chroma");


	video_open("test.mp4");
	video_set_volume(vol);

	show_debug_message("video init ok");
}
else { show_debug_messsage("video error fail"); doit = false; instance_destroy(); } // oh no.
```

This code checks that shaders can be used, and that shader `shdVideo` was compiled, then it defines a few variables for sound, video width and video height, if shader wasn't compiled, it destroys itself.

Then it opens a video stream to file `test.mp4` which is a H.264 AAC video with 1280x720 resolution (matches `video_{width,height}` variables!)

After Create event paste this in the Draw event:
```
/// @description Draw video frame

if (!doit) exit;

var arr_rv = video_draw();
if (arr_rv[0] < 0)
{
	video_close();
	show_debug_message("video playback finished");
	instance_destroy();
}
else
{
	var _surface = arr_rv[1];
	var _chroma_surface = arr_rv[2];
	if (surface_exists(_surface) && surface_exists(_chroma_surface))
	{
		shader_set(shdVideo);
		var _tex_id = surface_get_texture(_surface);
		var _chroma_tex_id = surface_get_texture(_chroma_surface);
		texture_set_stage(video_sampler, _chroma_tex_id);
		gpu_set_texfilter(false); //disable interpolation ???
		draw_primitive_begin_texture(pr_trianglestrip, _tex_id);
		draw_vertex_texture(0, 0, 0, 0);
		draw_vertex_texture(video_width, 0, 1, 0);
		draw_vertex_texture(0, video_height, 0, 1);
		draw_vertex_texture(video_width, video_height, 1, 1);
		draw_primitive_end();
		shader_reset();
	}
}
```

This is a little bit harder:
1) It calls `video_draw()` (look below for function descriptions!)
2) Checks that the first cell's value is less than 0, if yes, it destroys itself.
3) Gets two surfaces, blackwhite and YUV ones.
4) Makes a texture, sets `shdVideo` shader, and then draws blackwhite surface together with YUV surface onto a texture. Then this texture is drawn onto the screen.
5) Resets the shader.

Make a shader called `shdVideo`, don't touch the vertex part, but in fragment part replace everything with this:
```
// 
// BlackWhite&YUV shader
// 
varying vec2 v_vTexcoord;
varying vec4 v_vColour;
uniform sampler2D v_chroma;

const float x = 1.164383;
const float y = 1.138393;
const float z = 1.138393;
const vec3 src_bias = vec3(16.0 / 255.0, 128.0 / 255.0, 128.0 / 255.0);
const mat3 src_xform = mat3(1.00000000 * x,  0.00000000 * y,  1.57480000 * z,
                            1.00000000 * x, -0.18732427 * y, -0.46812427 * z,
                            1.00000000 * x,  1.85560000 * y,  0.00000000 * z);
void main()
{
    float yy = texture2D(gm_BaseTexture, vec2(v_vTexcoord.x, v_vTexcoord.y)).r;
    vec2 cbcr = texture2D(v_chroma, vec2(v_vTexcoord.x, v_vTexcoord.y)).rg;
    vec3 yuv = vec3(yy, cbcr);
    yuv -= src_bias;
    yuv *= src_xform;
    gl_FragColor = vec4(yuv, 1.0);
}
```
(don't forget to save the shader!)

Then place this object in your room on position 0,0. And if everything is fine... the video should play...

## Functions:

### video_open(path)
- Opens a video stream. The video file must be added to Included Files and be one of these formats:
  1) MP4 (.mp4, .m4a, .m4v) with video codec H.264 and audio codec AAC
  2) WebM (.webm) with video codec VP8 or VP9 and audio codec Vorbis
  3) Mastorka (.mkv) with video codec H.264, VP9 or VP8 and audio codec AAC or Vorbis

It's better that the video's resolution would match Switch's one, (1280x720, HD)

### video_close()
- Closes a video thread.

### video_set_volume(value)
- Sets video's volume (can be from 0 to 1), buuuuuut it turns out it doesn't work, I tried in 2.2.5 and in 2.2.3, even on a real console, doesn't work. :(

### video_draw()
- Draws the current video frame, returns an array with three elements.
  0 - video status, (0 - all is fine, -1 - an error occured, -2 - playback finished)
  1 - blackwhite surface
  2 - yuv surface

That's it!


Credits:
xHR - testing on a real switch.

Denis - testing on a real switch №2 and proving that `video_set_volume` is indeed broken.

