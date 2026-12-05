# Restructure `CLAGS__VALUE_TYPES`

- STATUS: OPEN
- PRIORITY: 80
- TAGS:improvement

`CLAGS__VALUE_TYPES` has grown significantly in width in the v4.0.0 release.
With v4.1.0 and autocompletion [Task 20260922-141307] this table will probably contain two more columns,
which will make it even harder to read.
Additionally, these and the last two columns will only contain 'private' content which probably shouldn't be defined in the header.
However, this macro serves as a single source-of-truth, which is a design that the library has been driven towards for a long time.

Still, we might consider finding a way to 'split' up the macro into a public section (up to the `Var Type` column)
and a private extension with the remaining fields in the implementation section, yet try to keep this an easily maintainable system.
