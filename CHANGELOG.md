# Changelog

## [v4.0.0] - 05.11.2026
### Added
- automatic usage alignment calculation
  - the usage alignment for each config is now calculated in the validation stage
  - new customizability with minimum and maximum alignment:
	- new `min_usage_alignment` and `max_usage_alignment` config options
	- new `CLAGS_DEFAULT_MIN_USAGE_ALIGNMENT` and `CLAGS_DEFAULT_MAX_USAGE_ALIGNMENT` macros for redefinable default values for the respective config options
- more customization of custom types
  - added new fields to `clags_custom_t`
	- `.usage`: a custom usage printing function of type `clags_usage_func_t`
	- `.validate`: a custom validation function of type `clags_validate_func_t`
  - added `clags_custom(name, verify, ...)` macro for easier creation of `clags_custom_t`
- new `.string_duplications` options field. Settings this enables string duplication and stores
  all duplicates in the provided `clags_allocs_t` struct
- new `clags_allocs_t` struct. A specialized dynamic array of `clags_alloc_t`s to store allocations.
  Free with the new `clags_allocs_free` function.
- new `CLAGS_SB_INIT_CAPACITY` macro, separate from `CLAGS_LIST_INIT_CAPACITY`
- new redefinable `CLAGS_API` and `CLAGS_PRIV` macros for function visibility customization
- new helper function `clags_arg_index` to get the index of an argument within a config's argument declaration array
- new error type `clags_error_t`: the error returned by `clags_parse` (see below) besides already known type also contains:
  - a pointer to the config that failed during parsing
  - a struct with pointers to the arg that failed and to the config to which that arg belongs. This is not populated for all error types. Check with the `.has_arg` field.
- added `clags_error(type, config)` and `clags_error_with_arg(type, config, arg, arg_config)` macros for simpler error creation
- added `clags_propagate_log_level(&config, level)` for propagating a log level to all child configs
- added `Clags_Error_ListOverflow` error to indicate that a list reached its maximum capacity
- added `Clags_Error_InvalidParams` error to indicate that invalid parameters were passed to `clags_parse`
- introduced the [tatr](https://github.com/tsoding/tatr) task and issue system
- added `CLAGS_KEEP_<GROUP>_TYPES` macros to un-strip previously ignored groupes (most useful in combination with `CLAGS_STRIP_NONCORE_TYPES`)
- new `clags_path_type_with_message` function wrapper of `clags_path_type` to additionally write an error message to a provided buffer
- added `clags_sb_vappendf` as a non-variadic version of `clags_sb_appendf`

### Breaking Changes
- `clags_parse` now returns `clags_error_t` instead of a config pointer.
  This allows for more detailed error reporting and removes parsing state from the config. Together with the next change,
  this makes `clags_config_t` just a wrapper around an args array with validation state.
- removed `.duplicate_strings` options field and the config-owned allocs list. This was done in favor of the new `.string_duplications` field
- removed `clags_config_free_allocs` in favor of the new `clags_allocs_free`
- added the `using` member name to the previously unnamed type-specific data unions in `clags_positional_t` and `clags_option_t`
  - this was required for full ISO-C99 compatibility, as unnamed members are not supported by the standard
  - type-specific data must now be accessed through `.using`, for example:
    - `.using.choices = &my_choices`
    - `.using.range = &my_range`
- removed `clags_config_with_options` due to reliance on non-standard static-scope variable assignments. Predefined option macros are now recommended, offering greater flexibility and future-proofing
- removed all explicit list initializer macros `clags_<type>_list` apart from `clags_custom_list`. This is to allow easier automatic addition and grouping of new types and to separate `Clags_Custom` lists from others syntactically
- removed previously deprecated `CLAGS_STRTOLL` and `CLAGS_STRTOULL` macros
- removed `CLAGS_USAGE_ALIGNMENT` macro
- removed floating point time parsing
  - this was done to remove conversion inconsistencies between `double` and `clags_time_t` and because it has had been a bit out-of-scope from the start
- `clags_error_t` has been renamed to `clags_error_type_t` while the old name now belongs to the new error struct
- renamed feature stripping macros 
  - renamed individual stripping macros `CLAGS_NO_<GROUP>_TYPES` -> `CLAGS_STRIP_<GROUP>_TYPES`
  - renamed `CLAGS_NO_COMPLEX_TYPES` -> `CLAGS_STRIP_NONCORE_TYPES`  
  These changes were made because the previous naming was imprecise and this naming works better with the new `CLAGS_KEEP_<GROUP>_TYPES` macros

### Changes
- clags is now fully ISO-C99 compatible
- `CLAGS__VALUE_TYPES` replaces `clags__types`
  - now with fields for validation and usage functions for each type
- `CLAGS__PATH_TYPES` replaces `clags__path_types`
  - now with a boolean field for indicating whether the type means existance
- `CLAGS__ERROR_TYPES` replaces `clags__errors`
- modularized type validation and usage printing
- added `CLAGS__FLAG_TYPES` to modularize flag setting
- increased default value of `CLAGS_LIST_INIT_CAPACITY` from `8` to `16`
- `clags_sb_appendf` now returns `int` instead of `void` to report the number of characters that (would) have been written, similarly to functions of the `printf`-family
- config-level logs using the default log handler now print the name of the config
- rewrote usage alignment handling and argument truncation
- updated to `strtoint.h` v3.0.0
- `clags_usage` and `clags_usage_to_file` now exit gracefully when an invalid config is passed
- `clags_usage` and `clags_usage_to_file` no longer automatically validate a config. This change makes these function side-effect free and to strengthen the usability of `clags_validate`
- removed the `clags__stat_struct`, `clags__stat_func` abstraction layer. On Windows, `clags_path_type` now uses winapi directly.
- renamed usage type names `subcmd` -> `subcommand`, `time_ns` -> `time`
- generalized time parsing so that both `clags_verify_time` and `clags_verify_time_ns` now share the same backend
- rewrote test suite
- config option `.description` is now no longer used by `clags_usage`. Technically. it is now obsolete but you can still use it yourself e.g. for logging

### Fixes
- removed unnecessary struct casts in creation macros to fix compiler errors in some older gcc version
- fixed immediate assignment of failed reallocations
- fixed implementation guard of `strtoint`-functions to match the declarations'
- better rounding in time conversions
- fixed multiple typos in error messages
- fixed capacity overflows in list reallocations
- disallowed `NaN` input for all verifiers using `CLAGS_STRTOD`
- fixed overflow check in time verifiers
- added validation check to prevent an `item_size` of a custom list from being `0`
- added validation check to prevent a range minimum to be greater than the maximum
- added validation checks to prevent invalid `clags_value_type_t`s and `clags_arg_type_t`s
- added validation checks to prevent duplicate choice and subcmd names
- added more thorough validation checks to choice and subcmd arguments
- added validation check for cyclic config usage
- fixed usage of wrong config to handle ignored arguments in `clags__parse_short_options_and_flags`
- `clags_parse` now always correctly reports `Clags_Error_Ok` if no error occurred
- fixed `clags_log_sb` to work with not yet zero-terminated strings
- arguments starting with the `.ignore_prefix` now get properly added to the `.ignored_args` when skipped by `clags__get_next_arg`
- added error message for using a sub-second time unit with a `Clags_TimeS` argument
- fixed incorrect usage of `errno` for path error message printing on Windows

---

## [v3.6.0] - 08.07.2026
### Added
- added modular feature-gating macros (`CLAGS_NO_INT_TYPES`, `CLAGS_NO_REAL_TYPES`, `CLAGS_NO_PATH_TYPES`, `CLAGS_NO_SIZE_TYPES`, `CLAGS_NO_TIME_TYPES`) to completely strip specific types and their verifiers from the binary
- added umbrella configuration macro `CLAGS_NO_COMPLEX_TYPES` to quickly disable all non-basic types at once
- added additional feature-gate macro `CLAGS_NO_STRTOINT` to remove the custom string-to-int converter if possible

### Changes
- isolated `<sys/stat.h>` header inclusion and cross-platform `stat`/`_stat64` wrapper definitions behind `CLAGS_NO_PATH_TYPES` to guarantee bare-metal and embedded environment compatibility

---

## [v3.5.2] - 05.07.2026
### Changes
- use O(1) address comparison for `clags_choice_index`

### Fixes
- check for pointer misalignment in `clags_subcmd_index` and `clags_choice_index`

---

## [v3.5.1] - 04.07.2026
### Changes
- improved duplicates validation: shadowing of reachable ancestor arguments is no longer allowed
- improved comments in implementation section
- use O(1) address comparison for `clags_subcmd_index`

---

## [v3.5.0] - 01.07.2026
### Added
- new custom strtoint api
  - `strtol`-like functions for all fixed-size integer types with two variants each
	- `strto(u)int<size>`: standard `strtol` behavior, uses `errno` for error propagation
	- `strto(u)int<size>_s`: safe/structured variant populating a result struct instead of just and `endptr`
  - `clags_strtoint_res_t`: the new result struct populated by the `_s` functions
	- conversion information: `endptr`, `negative`, `leading_spaces`
	- error flags: `invalid_base`, `no_digits`, `out_of_range`
### Changes
- all internal verifiers now use the new `clags_strtoint..` functions instead of `strtoll` and `strtoull`
- improved integer verification error messages
- deprecated `CLAGS_STRTOLL` and `CLAGS_STRTOULL` redefinable macros since they are obsolete now

---

## [v3.4.1] - 23.06.2026
### Changes
- added compiler format checks to `clags_sb_appendf`

---

## [v3.4.0] - 23.06.2026
### Added
- new redefinable macros `CLAGS_STRTOLL`, `CLAGS_STRTOULL` and `CLAGS_STRTOD`
### Changes
- with the above macros, clags can now be configured to not depend on `stdlib.h`

---

## [v3.3.2] - 12.06.2026
### Added
- new example `06_time` to demonstrate the `Clags_TimeS` and `Clags_TimeNS` types

### Changes
- renamed all examples starting with `06_1_custom` to `07_1_custom` and so on to make room for the time example
- changed the display type name of `Clags_TimeS` from `time_s` to `time` to hide this implementation detail from the user of the application
- updated documentation about the time value types to include the new compound time string support
- renamed some internal parameters to make the code more readable

---

## [v3.3.1] - 11.06.2026
### Changes
- `Clags_TimeS` and `Clags_TimeNS` values now support compound time strings like `1h2m17s`

---

## [v3.3.0] - 07.06.2026
### Added
- new `clags_config_duplicate` function
  - a more general version of `clags_config_duplicate_string` which works with a size slice or raw data

### Fixes
- `clags_free` had a critical bug where a wrong index was used for array indexing

---

## [v3.2.0] - 04.06.2026

### Added
- new `clags_usage_to_file` function
  - identical behavior to `clags_usage` but with a specifiable output file stream

---

## [v3.1.0] - 03.06.2026

### Added
- new recursive version of `clags_config_free`: `clags_free`

### Fixes
- parent flag suggestion now also works when a child config has inheritance disabled
- `clags_parse` no longer unnecessarily collects option and flags

---

## [v3.0.0] - 28.05.2026

### Added
- Argument inheritance:
  - added the `.inherit` flag to option and flag definitions
  - all such declared arguments are shared with all child configs automatically
  - added `.no_inheritance` flag to config options to disable inheritance for a specific config
- `clags_validate` is now part of the api to cover cases where `clags_usage` is called on a child config without the root config having been validated
- duplicate flag and option definitions are now detected for the entire scope of each config
- new `CLAGS_MAX_INLINE_CHOICES` macro: set the maximum amount of choices to print inline when `.print_no_details` is set
- new `Clags_Float` and `Clags_Double` value types
- new `Clags_Int`, `Clags_UInt` and `Clags_Real` value types with new custom ranges, respectively
  - custom ranges:
	- added `clags_<int/uint/real>_range(min, max)` macros and `.range` field for arguments of these types
- new `clags_custom_t` type for custom type definition:
  - you can now create a custom type with a name verification function and also additional custom arguments
  - this allows you to have multiple custom types share the same verification function
- exposed internal verifiers:
  - all verifiers such as `clags_verify_int32` are now part of the api
  - this allows custom types to inherit/extend functionality of already existing ones
- redefinable `CLAGS_PANIC` macro used by `clags_assert` and `clags_unreachable`
- new examples `06_2_custom_inheritance` and `10_allocator`
- added more tests

### Breaking Changes
- `.custom` field now expects a pointer to the new `clags_custom_t` struct
- removed `clags_custom_verify_func_t`, custom verifiers now use the same signature as all internal verifiers
- allocation macros are now parameterized, this is to add support for non-size-tracking custom allocators like arenas
  - `CLAGS_CALLOC(count, size)`
  - `CLAGS_REALLOC(ptr, oldsz, newsz)`
  - `CLAGS_FREE(ptr, sz)`
- removed `clags_args_t` from api since it was only used internally
- renamed `clags_timeS_list` and `clags_timeNS_list` to `clags_time_s_list` and `clags_time_ns_list`, respectively

### Changes
- completely re-wrote the parser and validator to cover more cases and make the code more readable
- removed dependency on `strings.h` and therefore no longer POSIX-dependent

### Fixes
- freeing duplicated strings now uses the correct size for custom allocators
  - a config's `allocs` list now stores pairs of allocated data and its size in bytes

---

## [v2.3.0] - 12.03.2026

### Added
- allow default input values for optional positional arguments

---

## [v2.2.0] - 05.03.2026

### Added
- `Clags_Number` value type: allows specifying numbers with arbitrary ranges.
  - Use `clags_range_t` and `.range` to define `min` and `max` values.

---

## [v2.1.0] - 04.03.2026

### Added
- support for specifying default input values for arguments via the `.default_input` field
  - default inputs are parsed according to the argument’s `value_type`
  - it is the caller’s responsibility to ensure the default string represents a valid value
  - default inputs are **not supported** for option lists
- added documentation and example usage for `.default_input`

### Changes
- improved error messages related to default input parsing
- removed generic error message for custom verifiers

---

## [v2.0.0] - 03.03.2026

### Breaking Changes
- `clags_list` now requires an explicit `clags_value_type_t`
- lists are now strictly type-safe

### Added
- `clags_path_type`, `clags_path_type_t` and `clags_path_type_name` for filesystem path classification
- improved list validators and stronger type consistency checks

### Changes
- refined error reporting for type mismatches

### Fixes
- removed extra newline in detailed choice usage output

---

## [v1.1.0] - 15.02.2026

### Added
- new `ignored_args` config option: allows the user to keep track of the arguments ignored via the `ignore_prefix`

---

## [v1.0.0] - 06.02.2026
the initial release
