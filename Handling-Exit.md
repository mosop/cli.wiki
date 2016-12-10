## The Ways to Exit

Crystal CLI provides the following ways to exit a command.

### Non Explicit

If `#run` normally returns, `.run` directly returns the #run's return value.

```crystal
class Command < Cli::Command
  def run
    ":)"
  end
end

Command.run # => ":)"
```

The return value of this compiled program depends on the Crystal compiler. (Probably 0)

```crystal
class Command < Cli::Command
  def run
    1
  end
end

Command.run # => 0
```

### Exceptional

If you raises an exception in a running context, Crystal CLI automatically rescues the exception only if the exception is one of the following types:

* Cli::Exit
* Optarg::ParserError

Otherwise, the process is forcefully terminated. In this case, an exit status may be other than 0 but depends on the exception.

```crystal
class Command < Cli::Command
  def run
    raise "ERROR!"
  end
end

Command.run # => raises the error
```

[WIP]

### help!

```crystal
class Command < Cli::Command
  def run
    help!
  end
end

Command.run # => 0
```

This command just ends after printing its help message. `Command.run` returns 0.

To print a message to STDERR and exit with an error code, use `:error` option.

```crystal
help! error: true
```

If the `:error` option is true, `run` method returns 1. To specify a number, use the `:code` option.

```crystal
help! code: 22
```

You can also let a command exit with an additional message:

```crystal
help! message: "You passed an illegal option! See help!"
```

Or simply:

```crystal
help! "You passed an illegal option! See help!"
```

Calling `help!` with the `:message` argument implies that the `:error` option is true. To exit normally, set false to `:error`.

### exit! and error!

`exit!` is more general purpose than `help!`.

```crystal
class Command < Cli::Command
  def run
    exit!
  end
end

Command.run # => 0
```

It just ends and returns 0 without a message.

To print a message:

```crystal
exit! "bye."
```

Or more variations:

```crystal
exit! help: true # equivalent to help!
exit! error: true # returns 1 as an exit code
exit! "message", error: true, help: true # equivalent to help!("message")
```

`error!` is similar to `exit!`, but the `:error` option is true as default.

```crystal
error! # ends with 1 as an exit code
error! "message" # equivalent to exit!("message", error: true)
error! code: 22 # specifies exit code
error! help: true # equivalent to help!(error: true)
error! "message", help: true # equivalent to help!("message")
```

### Displaying Help on Parsing Error

If a parsing error occurs, a help message automatically will be displayed.

```crystal
class Bookmark < Cli::Command
  class Options
    arg "url", required: true, desc: "a URL to be bookmarked"
  end
end

Command.run
```

This prints:

```
Parsing Error: The URL argument is required.

bookmark URL

Arguments:
  URL  a URL to be bookmarked
```

If you want to disable the feature, use the `CommandBase.disable_help_on_parsing_error!` method.

```crystal
class Bookmark < Cli::Command
  disable_help_on_parsing_error!

  class Options
    arg "url", required: true, desc: "a URL to be bookmarked"
  end
end
```

This only prints an error message:

```
Parsing Error: The URL argument is required.
```