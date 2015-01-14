# char ReadFile(std::string file)

## Arguments

std::string `file`: The name of the file to read. This is passed directly to a `std::ifstream` so the normal rules for that
apply.

## Returns
One of the following `char` values:

`INI_READ_SUCCESS = 0;` File was read successfully

`INI_READ_COULDNT_OPEN = 1;` File doesn't exist or can't be read

`INI_READ_MALFORMED = 2;` Header missing a `]` or non-header line with no `=` (and therefore not a valid key)

`INI_READ_NO_HEADERS = 3;` No headers found: the file must be empty, or contain just comments and/or blank lines.

`INI_READ_KEY_WITH_NO_HEADER = 4;` Keys were found before the first header was.

