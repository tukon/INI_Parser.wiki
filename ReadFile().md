# char ReadFile(std::string file)

Reads the contents of the file into memory so the keys in it can be processed. Afterwards it should be unloaded with [`Unload()`](https://github.com/Zelda64fan/INI_Parser/wiki/Unload()) to avoid wasting memory.

## Arguments

`std::string file`: The name of the file to read. This is passed directly to a `std::ifstream` so the normal rules for that
apply.

## Returns
One of the following `char` values:

`INI_READ_SUCCESS = 0;` File was read successfully

`INI_READ_COULDNT_OPEN = 1;` File doesn't exist or can't be read

`INI_READ_MALFORMED = 2;` Header missing a `]` or non-header line with no `=` (and therefore not a valid key)

`INI_READ_NO_SECTIONS = 3;` No sectoins found: the file must be empty, or contain just comments and/or blank lines.

`INI_READ_KEY_WITH_NO_SECTION = 4;` Keys were found before the first section was.

