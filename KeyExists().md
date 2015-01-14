# bool KeyExists(std::string section, std::string key)

Used to check if a key exists without too much mucking around with exceptions. Is not case sensitive. Keep in mind that just because it exists doesn't mean it holds usable data.

## Arguments
`std::string section`: Name of the section to look in. An exception is thrown if it doesn't exist: see below.

`std::string key`: Name of the key to look for.

## Returns
`true` if the key exists, `false` if it does not.

## Exceptions

Will throw [`sectionNotFoundException`](https://github.com/Zelda64fan/INI_Parser/wiki/SectionNotFoundException) if `section` is not found.