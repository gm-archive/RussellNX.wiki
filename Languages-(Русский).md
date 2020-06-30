# Получение языка системы.

Иногда вашей игре нужно получить текущий язык системы, и как правило люди используют для этого функцию `os_get_language`.

Что мешает использовать туже функцию на свитче? Ну, она довольно плохо работает.

У свитча есть собственная функция которая возвращает "предпочтительный язык" (`switch_language_get_desired_language()`) но она вернёт нужное значение только если вы пометили поддерживаемые языки в менюшке RussellNX. В противном случае она вернёт фиг знает что.

Я набросал скрипт который работает как `os_get_language()`, пользуйтесь.

```
/// @desc os_get_language_switch()
if (os_type != os_switch) return os_get_language();
else
{
    var _langstr = string(switch_language_get_desired_language()); // can be -1 (not string) if not ticked as supported.
    var _langlen = string_length(_langstr);
    if (_langlen > 2) _langstr = string_delete(_langstr, 2 + 1, _langlen); // Strip out region code, os_get_language() doesn't return a region code. ("en-US" -> "en")
    return _langstr;
}
```