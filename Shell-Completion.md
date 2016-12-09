Every command can automatically generate a shell completion script.

```crystal
class TicketToRide < Cli::Command
  class Options
    string "--by", any_of: %w(train plane taxi)
    arg "for", any_of: %w(kyoto kanazawa kamakura)
  end
end

puts TicketToRide.generate_bash_completion # prints a script
```

## Supported Shell Environments

* bash
* zsh


See [the sample Gist](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a).