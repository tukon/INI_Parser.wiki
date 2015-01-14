# bool KeyExists(std::string section, std::string key)

## Arguments
`std::string section`: Name of the section to look in. An exception is thrown if it doesn't exist: see below.

`std::string key`: Name of the key to look for.

## Returns
`true` if the key exists, `false` if it does not. This does not indicate whether the key actually holds data (it could exist and contain `""`)

## Exceptions

Will throw [`sectionNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/SectionNotFoundException) if `section` is not found.