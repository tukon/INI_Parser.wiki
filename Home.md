# INI_Parser

A simple C++ class for parsing INI files.

It's for reading files structured like this:

```
; Lines starting with ; or # are comments
[Section0]
key0=value0
key1=value1
key2=value2
; ...

[Section1]
key0=value0
key1=value1
; ...
```

You use it like this:

```
#include "INI_Parser.h"

...

INI_Parser ip;
ip.ReadFile("file.ini");
try {
	value1 = ip.GetKeyValue("Section", "Key1");
	value2 = ip.GetKeyValue("Section", "Key1");
	...
} catch (SectionNotFoundException h) {
	std::cout << "Section " << h.GetName() << " wasn't found" << std::endl;
} catch (KeyNotFoundException k) {
	std::cout << "Key " << k.GetSectionName() << "/" << k.GetName() <<
		" wasn't found" << std::endl;
}
ip.Unload()
```

To use it you only need the `INI_Parser.h` and `INI_Parser.cpp` files.
More information is available on the pages below and in the [`INI_Parser.h`](https://github.com/Zelda64fan/INI_Parser/blob/master/INI_Parser.h) file.

## Reference

### Functions

- [ReadFile()](https://github.com/Zelda64fan/INI_Parser/wiki/ReadFile%28%29)
- [SectionExists()](https://github.com/Zelda64fan/INI_Parser/wiki/SectionExists%28%29)
- [KeyExists()](https://github.com/Zelda64fan/INI_Parser/wiki/KeyExists%28%29)
- [GetKeyValue()](https://github.com/Zelda64fan/INI_Parser/wiki/GetKeyValue%28%29)
- [Unload()](https://github.com/Zelda64fan/INI_Parser/wiki/Unload%28%29)

### Exceptions

- [SectionNotFoundException](https://github.com/Zelda64fan/INI_Parser/wiki/SectionNotFoundException)
- [KeyNotFoundException](https://github.com/Zelda64fan/INI_Parser/wiki/KeyNotFoundException)