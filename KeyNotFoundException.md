# class KeyNotFoundException

Thrown by [`GetKeyValue()`](https://github.com/Zelda64fan/INI_Parser/wiki/GetKeyValue%28%29) if the specified key does not exist in the file. This and [`SectionNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/SectionNotFoundException) will not be thrown at the same time. If this is thrown, it is safe to assume the section you're looking in exists.

## Functions

`std::string GetHeaderName()`: Name of the header the key is supposedly located in.

`std::string GetName()`: Name of the key that wasn't found.