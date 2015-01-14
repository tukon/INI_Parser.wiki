# std::string GetKeyValue(std::string section, std::string key)

Used to get the value of a particular key, as a string. The section and key names are not case sensitive. If it's supposed to be something else (like a number or something) you'll have to convert it yourself. It could return an empty string, if there's an entry like this in the file:

```
key=
```

## Arguments

`std::string section`: The section to look in. An exception is thrown if it doesn't exist: see below.

`std::string key`: The key to look for. An exception is thrown if it doesn't exist: see below.

## Returns

The value of the key as an `std::string`.

## Exceptions

Throws [`SectionNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/SectionNotFoundException) if the section doesn't exist, and [`KeyNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/KeyNotFoundException) if the key doesn't.