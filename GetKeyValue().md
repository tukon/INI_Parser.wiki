# std::string GetKeyValue(std::string header, std::string key)

## Arguments

`std::string header`: The header to look in. An exception is thrown if it doesn't exist: see below.

`std::string key`: The key to look for. An exception is thrown if it doesn't exist: see below.

## Returns

The value of the key as an `std::string`. If it's supposed to be something else (like a number or something) you'll have to convert it yourself. It could return an empty string, if there's an entry like this in the file:

```
key=
```

## Exceptions

Throws [`HeaderNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/HeaderNotFoundException) if the header doesn't exist, and [`KeyNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/KeyNotFoundException) if the key doesn't.