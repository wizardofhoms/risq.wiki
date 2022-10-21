
In order to ease development and keep the (rather large) codebase structured, the [bashly CLI framework](https://bashly.dannyb.co) is used.
The following contents are mostly identical to those in [risks](https://github.com/wizardofhoms/risks/wiki/Development).

## Installing bashly

Bashly requires ruby, and the bashly gem. To install all of them in the TemplateVM:
```
sudo apt install ruby
gem install bashly
sudo poweroff
```
Alternatively, if you want to install the bashly gem in the development AppVM:
```
gem install --user-install bashly
```

## Code base 

### Structure
The codebase is structured according to bashly conventions and usage.
- `settings.yml` holds the general settings used by bashly when searching for YAML declarations, 
  shell code, and for generating the final script.
- `Makefile` is used to adjust for a few things that bashly doesn't handle, and to bundle the 
  process into one command/workflow.
- `risks` is the final generated CLI script.
- `src/` contains all the code needed by bashly to generate our CLI script.

In [src/](https://github.com/wizardofhoms/risks/tree/master/src), the code is structured as the following:
- `<command_files>...` - All files corresponding to CLI commands. Note that they are named 
  after their CLI command position (eg. `risq pass` command code is contained in `pass_command.sh`)
- `lib/` - Contains the code used by CLI commands in `src/`, split into files depending on their role. 
- `lib/validations/` - Contains all functions used to validate CLI args/flags when parsing command.
  after their CLI command position (eg. `risq pass` command code is contained in `pass_command.sh`)

Additionally (still in `src/`), some files have a special role:
- `bashly.yml` is the root YAML declaration scanned by bashly. It comprises the list of required binaries,
  a list of other YAML files in which commands are declared, the version tag (generated in the `Makefile`),
  and some hidden commands.
- `header.sh` contains the shebang header to be included at the top of our final CLI script (here, a `zsh` shebang)
- `initialize.sh` contains shell code that is to be executed before any command is actually run. In this script,
  we initialize global variables (sometimes parsing them from the `risks` configuration file), and perform other
  pre-run checks that are not handled by the rest of our code.

### Additional notes on the code
- Although the resulting script is a ZSH script (with the corresponding shebang header), all files in the `src/` 
  directory must have the `.sh` extension for bashly to scan and recognize them.
- Note that although each `<subject>_command.sh` file does not declare a corresponding function, bashly will
  actually include the code in the file into a function named `risq_subject_command`, so if you happen to
  develop with checkers like shellcheck, and that warnings are raised about not being allowed to declare local
  variables, you can safely ignore/mute them. This also applies to any error/warning caused by you using zsh syntax.

### Conventions on code structure
Since bashly offers some facilities for querying our command args and flags, we try to split the functionality like this:
- Command files (eg. `pass_command.sh`) are charged of initializing, setting and checking the command args/flags.
- The command file then calls on specialized functions located in `src/lib/`, passing the arguments the latter require.
  Accordingly, most of the functions in the `lib/` directory do (and should) document on the parameters they require.
- As a result, some command files are only made of a single line (a `lib/` function call ).


## Development workflow (adding commands)

### Declaring the command interface with YAML
We first use a YAML file to declare some commands. Here is the file `bashly.yml` in which we declare
the `pass` command and its subcommands, arguments and flags, located in `src/`:

```yaml
name: risq 
help: RISK AppVM client 
version: 0.1.0

dependencies:
  - qvm-pass

commands:
  - name: pass 
    help: "Use the password-store in vault"
    args:
      - name: command
        help: "Pass command to use"
      - name: arguments
        help: "Arguments to give to pass program"
        repeatable: true
```

We then generate the corresponding `sh` command files:
```
bashly generate
```

### Implementing the command
We now have the following files in our directory:
```
src/
    lib/                            # Library code, called by commands
    bashly.yml                      # Root CLI YAML declaration
    pass_command.sh                 # The risq pass command implementation
risq                               # The risq CLI generated with all .sh files
```

The `risq pass` command file looks like:
```bash
local command arguments
command="${args[command]}"
arguments=( "${args[arguments]}" )

case "${command}" in
    (show) pass_show_once "${arguments[@]}" ;;
    *) qvm-pass "${arguments[@]}" ;;
esac
```

It calls some functions defined in `/src/lib/pass.sh`:
```bash
# Ask the vault to show the ouput of a password
pass_show ()
{
    local password
    password=$(qvm-pass "${@}" | head -n 1)

	#copies the password to clipboard
	echo -n "${password}" | xclip -selection clipboard
	echo "Password has been saved in clipboard"
	echo "Press CTRL+V to use the content in this qube"
	echo "Press CTRL+SHIFT+C to share the clipboard with another qube"
	echo "In the other qube, press CTRL+SHIFT+v and then CTRL+V to use the clipboard content"
	echo "Local clipboard will be erased is ${PASS_TIMEOUT} seconds"
    ( sleep "${PASS_TIMEOUT}"; echo -n "" |xclip -selection clipboard;) &
}

# Ask the vault to show the output of a password, and clear
# the clipboard after one paste event/action.
pass_show_once ()
{
    local password
    password=$(qvm-pass "${@}" | head -n 1)

	#copies the password to clipboard
	echo -n "${password}" | xclip -selection clipboard -loops 1 
	echo "Password has been saved in clipboard"
	echo "Local clipboard will be erased after 1 use"
}
```

### Generating the final CLI
Then, we generate the CLI again with the command:
```
bashly generate
```

If you look into the `risq` binary, you will see that the code above is now
encapsulated into the following function:
```bash
risq_pass_command () {
    # Code goes here
}
```

## Useful library code

There are a few files worth of interest for developers:
- `src/initialize.sh` contains all the code that is evaluated before any command code is ran.
  In it are defined the global variables (`GPGPASS`, `IDENTITY`, and many more). Some functions
  are also ran in this file, to ensure a configuration file exists, load values from it,
  check hush udev rules are correctly linked, etc.
- `lib/logging.sh` contains all the code for logging output to the console, with `_message`,
  `_verbose`, `_warning`, and `_failure` (which will exit the program when being called)
- `lib/run.sh` contains a `_run` function taking an arbitrary number of arguments to be
  evaluated, conveniently splitting and storing stdout and stderr output, and returning
  the command's exit code. 
  This function is very useful so as to mute most of the messages that you would not want
  to be printed when another function/command is calling it.
  This function goes in hand with `_catch`, which checks the exit code of the last command,
  and will trigger `_failure` if non-nil, also printing the stored stderr buffer.
- `src/lib/validations/` is a directory containing functions used as argument/flag validation
  functions. See [this page](https://bashly.dannyb.co/advanced/validations/) to learn the naming and behavior conventions for these functions.
 
## Additional resources

The Bashly documentation is very well made:
- The [website documentation](https://bashly.dannyb.co) can be followed as a progressive tutorial.
- Various examples for each functionality can be [found here](https://bashly.dannyb.co/examples/).

