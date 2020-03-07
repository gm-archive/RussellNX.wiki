# Видео

И так, вы хотите играть видеофайлы в GMS2 на Свитче?

Подумайте ещё раз............. всё ещё хотите? окей...

Сейчас покажу как...

Создайте объект `objVideoPlayer` и в Create Event добавьте:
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

Этот код сначала проверяет что шейдеры можно использовать, и что шейдер `shdVideo` был собран успешно.

Затем он создаёт переменную для громкости, а так-же создаёт переменные для высоты и ширины видео.

После этого он открывает видео файл test.mp4 который добавлен в Included Files с разрешением 1280x720, видео кодеком H.264 и аудио кодеком AAC.

Теперь в Draw Event добавьте:
```
/// @description Draw video frame

if (!doit) exit;

var arr_rv = video_draw();
if (arr_rv[0] < 0)
{
	video_close();
	show_debug_message("беды с башкой прошли...");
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

Тут всё чуть сложнее,
1) Код вызывает функцию `video_draw()` (см. ниже для описания всех функций!)
2) Проверяет что число в первом элементе меньше нуля, и если да уничтожает `objVideoPlayer` и закрывает видео поток.
3) Получает два сурфа, чёрнобелый и "цветной".
4) Создаёт текстуру, применяет шейдер `shdVideo`, и через него рисует на текстуру чёрнобелый сурф а поверх него уже цветной, затем рисует текстуру на экран.
5) Убирает шейдер.

Теперь создайте шейдер, назовите его `shdVideo`, Vertex Shader не трогайте а вот в Fragment Shader замените всё что там есть на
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
(не забудьте сохранить шейдер)

Теперь поставьте объект в комнату на позицию 0,0. И если всё произошло успешно, звёзды сошлись в форме Расселла Кая и вы стоите на одной ноге смотря в потолок, видео должно играться...

## Описания функций:

### video_open(path)
- Открывает видео файл. Видео файл должен быть в одном из следующих форматов:
  1. MP4 (.mp4, .m4a, .m4v) где видео кодек H.264 и аудио кодек AAC
  2. WebM (.webm) где видео кодек VP8 или VP9 и аудио кодек Vorbis
  3. Mastorka (.mkv) где видео кодек H.264, VP9 или VP8 и аудио кодек AAC или Vorbis

  Ширину и высоту видео для избежания проблем лучше делать как разрешение свитча (1280x720, HD)


### video_close()
- Закрывает видео поток.

### video_set_volume(value)
- Ставит громкость видео, от 0 до 1. Но т.к. у йойо beda s bashkoy, она не работает, во всяком случае на 2.2.5 так точно. Проверенно на реальной консоли на прошивке 9.1.0.

### video_draw()
- Возвращает массив с тремя элементами.

  0 - статус видео. (0 - всё хорошо, -1 - произошла ошибка, -2 - проигрывание видео завершено)

  1 - сурф с текущим кадром видео... чёрнобелым... ребят пришлите там к йойо медиков, у них beda s bashkoy.

  2 - сурф с текущим кадром видео но уже с цветными данными в формате YUV.


спасибы:

влад рашевский aka админ группы Custom Nintendo в VK - тест на реальном свитче.

денис сысоев - тест на реальном свитче №2 а то я думал громкость не ставится только на одном свитче, оказалось баг гамака.


тестовый проект "взял и запустил": https://github.com/nkrapivin/GMSSwitchVideoTest