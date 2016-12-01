You can automatically generate a bash completion script for your command.

```crystal
class TicketToRide < Cli::Command
  class Options
    string "--by", any_of: %w(train plane taxi), default: "train"
    arg "for", any_of: %w(kyoto kanazawa kamakura)
  end
end

puts TicketToRide.generate_bash_completion # prints a script
```

See [the sample Gist](https://gist.github.com/mosop/9cb319d610ea56e2c874f8bab92fa63a).