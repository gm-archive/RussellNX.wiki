# Languages


Meow, dear nekos! Today I'm gonna show you how to get current system language on Switch.

First, you may ask, why not just use `os_get_language()`? Simple, it doesn't work. xD (just look at Undertale source code for reference)

Second, Switch will return a language only if it exists in control.nacp (meaning you've ticked it as Supported and added an icon/name/publisher to it), ~~it is not yet supported in RussellNX but a team of hard working cats are working on it!~~ since RussellNX 1.3 it is now supported!

Here's a simple script which will mimic the behaviour of `os_get_language` and this should be enough for most cases:
```
/// @desc os_get_language_switch()
if (os_type != os_switch) return os_get_language();
else
{
    var _langstr = string(switch_language_get_desired_language()); // can be -1 (not string) if not ticked as supported.
    var _langlen = string_length(_langstr);
    if (_langlen > 2) _langstr = string_delete(_langstr,2 + 1,_langlen); // Strip out region code, os_get_language() doesn't return a region code. ("en-US" -> "en")
    return _langstr;
}
```