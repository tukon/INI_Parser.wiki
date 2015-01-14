# bool SectionExists(std::string section)

Used to check if a section exists without mucking around with exceptions. Is not case sensitive.

## Arguments

`section`: Name of the section to look for.

## Returns

`true` if the section exists in the file, `false` if it doesn't. Just because it exists, doesn't mean it has keys.