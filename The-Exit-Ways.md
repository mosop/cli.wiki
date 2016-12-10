Crystal CLI provides the following ways to exit a command.

## Normal Return

If `#run` normally returns, `.run` directly returns the #run's return value.

```crystal
class Smiley < Cli::Command
  def run
    ":)"
  end
end

Smiley.run # => ":)"
```

The exit code of this compiled program depends on the Crystal compiler.

## Explicit Exit

If an exiting method, such as #exit!, is called in a running context, an Cli::Exit exception is raised. The exception is automatically rescued and the standard `exit` method is called with setting the status to a specified code. 

```crystal
class Error < Cli::Command
  def run
    exit! code: 1
  end
end

Error.run # exits the program with 1 as an exit code
```

For more information about the exiting methods, see [[Using Exiting Methods]].

## Parsing Error

If an Optarg::ParserError exception is raised in a running context, the exception is automatically rescued and converted to a new Cli::Exit exception. Then the newly created exception is raised and automatically rescued again.

The attributes of the created exception are set to:

* exit code: 1
* error message: the parsing error message with the command's help message

```crystal
class Angel < Cli::Command
  class Options
    arg "smile", required: true, desc: "something smiley"
  end

  def run
    puts args.smile
  end
end

Command.run %w()
```

This prints an error message to STDERR and exits the program with 0 as an exit code.

Output:

```sh
Parser Error: The SMILE argument is required.

angel SMILE

Arguments:
  SMILE  something smiley
```

### Disabling Help on Parsing Error

To disable a help message on parsing error, call the disable_help_on_parsing_error! method.

```crystal
class Angel < Cli::Command
  disable_help_on_parsing_error!

  class Options
    arg "smile", required: true, desc: "something smiley"
  end

  def run
    puts args.smile
  end
end

Command.run %w()
```

This only prints:

```
Parser Error: The SMILE argument is required.
```

## Exception

If an exception is raised in a running context, the exception is automatically rescued only if the exception is one of the following types:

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