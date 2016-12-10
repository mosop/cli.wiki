## Generating Completion Scripts

Every command can automatically generate its shell completion script.

The supported shell environments are:

* bash
* zsh

To generate a script, use the generate_xxx_completion method of a command class.

```crystal
class TicketToRide < Cli::Command
  class Options
    string "--by", any_of: %w(train plane taxi)
    arg "for", any_of: %w(kyoto kanazawa kamakura)
  end
end

puts TicketToRide.generate_bash_completion
# or
puts TicketToRide.generate_zsh_completion
```

See [the gist for bash](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a) and [the gist for zsh](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a).

### Zsh: Function vs Sourced Script

By default, generate_zsh_completion returns a script used as a zsh function. To generate a script that can be sourced, set the functional option to false.

```crystal
TicketToRide.generate_zsh_completion(functional: false)
```

## Setting Completion Methods

You can set a completion method to each command line option/argument.

The method types are:

* word-list
* action
* command

### Word-List

An Array(String) value that replies word strings as completions.

```crystal
class Horoscope < Cli::Command
  string "--star", completion: %w(
    aries
    taurus
    gemini
    cancer
    leo
    virgo
    libra
    scorpio
    sagittarius
    capricorn
    aquarius
    pisces
  )
end
```

An example output:

```sh
$ horoscope --star
aries        gemini       leo          libra        sagittarius  aquarius
taurus       cancer       virgo        scorpio      capricorn    pisces
$ horoscope --star a
aries  aquarius
```

### Action

A Symbol value that is set as the -A option of the Bash's compgen command.

The available types are:

* alias
* arrayvar
* binding
* builtin
* command
* directory
* disabled
* enabled
* export
* file
* function
* group
* helptopic
* hostname
* job
* keyword
* running
* service
* setopt
* shopt
* signal
* stopped
* user
* variable

```crystal
class Myexec < Cli::Command
  arg "command_name", completion: :command
end
```

An output example:

```sh
$ myexec
Display all 2097 possibilities? (y or n)
$ myexec cr
crenv    cron     crontab  crystal
```

For more information the compgen's -A option, see [the Bash's manual](https://www.gnu.org/software/bash/manual/html_node/Programmable-Completion-Builtins.html).

#### Emulating the Bash's Action on Zsh (Experimental)

For Zsh, Crystal CLI emulates the compgen command by the environment-dependent code.