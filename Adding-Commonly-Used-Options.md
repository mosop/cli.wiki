## Help

The `Options.help` method adds the `-h` and `--help` options to your command. These options can be used to print a help message.

```crystal
class Command < Cli::Command
  class Options
    help # equivalent to on(%w(-h --help)) { command.help! }
  end
end
```

You can change the option's name:

```crystal
class Command < Cli::Command
  class Options
    help "--show-help"
  end
end
```

## Version

The `Options.version` method adds the `-v` and `--version` options to your command. These options can be used to print a version string.

```crystal
class Command < Cli::Command
  class Options
    version # equivalent to on(%w(-v --version)) { command.version! }
  end
end
```

You can change the option's name:

```crystal
class Command < Cli::Command
  class Options
    version "--show-version"
  end
end
```