#### Basic syntax:
```
/commandname [subcommandgroups] [subcommands] OptionType:optionName (OptionType:optionname)
```

To elaborate:

#### Subcommandgroups & Subcommands
```
[Subcommand1, Subcommand2, Subcommand3]
```

#### Options

Required options:
```
OptionType:optionName
```

Optional options:
```
(OptionType:optionName)
```

If the option has choices, add `[]` which contains the choices like:
```
OptionType:optionName[Choice1, Choice2, Choice3]
```

### Examples

User info command:
```
/user-info User:user
```

Profile command:
```
/profile [view, edit]
```
Because this command has a different signature after the subcommand type, no further signature is shown.
This has to be displayed afterwards:
```
/profile view User:user
```
```
/profile edit
```