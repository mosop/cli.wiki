Every command can automatically generate a shell completion script.

## Supported Shell Environments

* bash ([sample](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a))
* zsh ([sample](https://gist.github.com/mosop/71cceb29a86931ef17a0fea766980f8c))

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