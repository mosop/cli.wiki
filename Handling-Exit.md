## The Ways to Exit

Crystal CLI provides the following ways to exit a command.

### Normal Return

If `#run` normally returns, `.run` directly returns the #run's return value.

```crystal
class Smiley < Cli::Command
  def run
    ":)"
  end
end

Smiley # => ":)"
```

The exit code of this compiled program depends on the Crystal compiler.

### Explicit Exit

If an exiting method, such as #exit!, is called in a running context, an Cli::Exit exception is raised. The exception is automatically rescued and the standard exit method is called with setting the status to a specified code. 

```crystal
class Error < Cli::Command
  def run
    exit! code: 1
  end
end

Error.run # exits the program with 1 as an exit code
```

### Parsing Error

If an Optarg::ParserError exception is raised in a running context, the exception is automatically rescued and converted to a new Cli::Exit exception. Then the newly created exception is raised and automatically rescued again.

The attributes of the created exception are set to:

* exit code: 1
* error message: the source ParserError's message with the command's help message (if not disabled)

```crystal
class Angel < Cli::Command
  class Options
    arg "smile", required: true, desc: "something smiley"
  end

  def run
    puts args.smile
  end
end

Command.run %w() # exits the program with 1 as an exit code
```

This prints to the standard error output:

```
Parser Error: The SMILE argument is required.

angel SMILE

Arguments:
  SMILE  something smiley
```

### Exception

If you raises an exception in a running context, the exception is automatically rescued only if the exception is one of the following types:

* Cli::Exit
* Optarg::ParserError

Otherwise, the process is forcefully terminated. In this case, an exit code may be other than 0 but depends on the Crystal compiler.

```crystal
class Command < Cli::Command
  def run
    raise "ERROR!"
  end
end

Command.run # => exits the program with raising the error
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