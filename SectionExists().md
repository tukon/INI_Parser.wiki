# bool SectionExists(std::string section)

Used to check if a section exists without mucking around with exceptions. Is not case sensitive. Keep in mind that just because it exists, doesn't mean it has keys.

## Arguments

`section`: Name of the section to look for.

## Returns

`true` if the section exists in the file, `false` if it doesn't.