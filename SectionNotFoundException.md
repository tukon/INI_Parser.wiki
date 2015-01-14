# class SectionNotFoundException

Thrown by [`KeyExists()`](https://github.com/Zelda64fan/INI_Parser/wiki/KeyExists%28%29) and [`GetKeyValue()`](https://github.com/Zelda64fan/INI_Parser/wiki/GetKeyValue%28%29) if the provided section wasn't found in the file. This and [`KeyNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/KeyNotFoundException) will not be thrown at the same time. If the section doesn't exist, the key obviously doesn't either. Unless it's in a different section.

## Functions

`std::string GetName()`: Returns the name of of the section that wasn't found.