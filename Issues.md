# Issues

Things that don't work like they should:

1. ~~Comments should start with a `;`. The `#` is OK too though.~~ *fixed*
2. ~~They're called sections, not headers.~~ *fixed*
3. Escape characters are not processed.
4. ~~Sections and keys should not be case sensitive.~~ *fixed*
5. "Global" settings may exist outside of headers, but this generates an error right now as there's no easy way to store them in the current implementation
6. A colon may be used in place of an equals sign. This is not supported right now.
7. Quoted and multi-line values are not supported, but probably should be
8. Extra whitespace at the beginning & ending of lines is not ignored