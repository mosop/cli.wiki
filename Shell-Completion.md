Every command can automatically generate a shell completion script.

Supported Shell Environments:

* bash
* zsh

## Bash Completion

For bash, use the generate_bash_completion method of command classes.

```crystal
class TicketToRide < Cli::Command
  class Options
    string "--by", any_of: %w(train plane taxi)
    arg "for", any_of: %w(kyoto kanazawa kamakura)
  end
end

puts TicketToRide.generate_bash_completion # prints a script
```

See [Gist](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a).

## Zsh Completion

For zsh, use the generate_bash_completion method of command classes.

```crystal
class TicketToRide < Cli::Command
  class Options
    string "--by", any_of: %w(train plane taxi)
    arg "for", any_of: %w(kyoto kanazawa kamakura)
  end
end

puts TicketToRide.generate_zsh_completion # prints a script
```

See [Gist](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a).

### Function and Sourced Script

By default, generate_zsh_completion returns a script used as a zsh function. To generate a script that can be sourced, set the functional option to false.

```
TicketToRide.generate_zsh_completion(functional: false)
```

