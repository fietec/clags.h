# Allow positional arguments besides subcommands

- STATUS: OPEN
- PRIORITY: 80
- TAGS:feature

For subcommands we currently validate that there must not be any other positional arguments before and 
after a subcommand argument. While the latter makes total sense, the former should not be an error since
it's more a matter of style and convention. Changing this should not break anything else so there is no
reason to disallow this.
