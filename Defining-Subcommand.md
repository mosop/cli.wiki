A subcommand is a child command that is categorized under a specific namespace. For example, the `git` command has its several subcommands, `clone`, `commit`, `push`, etc.

To define subcommands, you do:

* define a *supercommand* class that inherits `Cli::Supercommand`,
* define subcommand names with the `comamnd` method in the supercommand class,
* define a module and name it "Commands" in the supercommand class and
* define command classes into the `Commands` module.

```crystal
class Git < Cli::Supercommand
  command "clone"
  command "commit"
  command "push"

  module Commands
    class Clone < Cli::Command
     # ...
    end

    class Commit < Cli::Command
      # ...
    end

    class Push < Cli::Command
      # ...
    end
  end
end
```

## Default Subcommand

You can mark one of subcommands as default. The default subcommand can be run without an explicit name in a command line.

```crystal
class Bundle < Cli::Supercommand
  command "install", default: true
  command "update"
  command "config"
  # ...
end

Bundle.run %w(install)  # explicitly runs install
Bundle.run %w()         # implicitly runs install
```