## Defining Commands

To define a command, define a class and inherit `Cli::Command`.

```
class Smile < Cli::Command
end
```

## Running Commands

To run a command, define a `#run` method in your command class and call the `.run` method with arguments.

```crystal
class Smile < Cli::Command
  def run
    puts ":I"
  end
end

Main.run
```

This prints:

```
:I
```

### Passing Arguments

You can pass arguments to a command.

```crystal
class Smile < Cli::Command
  def run
    puts "#{args[0]} :I"
  end
end

Main.run %w(hello)
```

This prints:

```
hello :I
```

