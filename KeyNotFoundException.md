# class KeyNotFoundException

Thrown by [`GetKeyValue()`](https://github.com/Zelda64fan/INI_Parser/wiki/GetKeyValue%28%29) if the specified key does not exist in the file.

## Functions

`std::string GetHeaderName()`: Name of the header the key is supposedly located in.

`std::string GetName()`: Name of the key that wasn't found.