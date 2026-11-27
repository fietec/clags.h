# Autocompletion

- STATUS: OPEN
- PRIORITY: 100
- TAGS: v4.1.0,feature

Add the `clags_autocomplete` function to print the autocompletion for the current argv and config
to a file (`stdout` by default).
Since the argument declarations already contain all the type-specific information, we should be able to 
output very precise completions such as the possible values for a choice argument etc.
The challenge is to find a common input and output format that is easy to adapt by the various shells:
- some shells split `--output=file` into multipile arguments
- the same goes for outputting (important for whether we should output e.g. `--format=JPEG` or just `JPEG` etc)
- some shells allow meta data to display (probably introduce some sort of separator that you can just split by)

The goal is to support at least the following shells:
- `bash`
- `zsh`
- `fish`
