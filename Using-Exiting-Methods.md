To invoke an *explicit exit*, use one of the exiting methods:

* exit!
* error!
* help!
* version!

## exit!

The exit! method is a general way to invoke an explicit exit.

### With No Argument

Without arguments, exit! simply exits the command. The exit code is set to 0.

```crystal
class Mytrue < Cli::Command
  def run
    exit!
  end
end

Mytrue.run
```

Output:

```sh
$ mytrue
$ echo $?
0
```

### With an Error

If the error option is true, the exit code is set to 1.

```crystal
class Myfalse < Cli::Command
  def run
    exit! error: true
  end
end

Myfalse.run
```

Output:

```sh
$ myfalse
$ echo $?
1
```

### With an Exit Code

You can specify the exit code.

```crystal
class Myfalse < Cli::Command
  def run
    exit! code: 1
  end
end
```

### With a Message

You can specify a message text that is printed before a command exits.

```crystal
class Bye < Cli::Command
  def run
    exit! message: "bye :)"
  end
end
```

Or simply:

```crystal
class Bye < Cli::Command
  def run
    exit! "bye :)"
  end
end
```

If a specified exit code is other than 0, the message is printed to STDERR.

```crystal
class DontSayGoodbye < Cli::Command
  class Options
    arg "greeting"
  end

  def run
    if /bye/ =~ args.greeting
      exit! ":(", code: 1 # to STDERR
    else
      exit! ":)" # to STDOUT
    end
  end
end
```

### With Help

If the help option is true, the command's help message will be printed.

```crystal
class HelpOrNothing < Cli::Command
  class Options
    bool "-h"
  end

  def run
    exit! help: true if options.h?
  end
end
```

If the message argument is set, both the specified message and the help message will be printed.

```crystal
class TheFriday < Cli::Command
  class Help
    header <<-EOS
    Don't execute it on Friday the 13th.
    EOS
  end

  def the_friday?
    Time.now.day == 13 && Time.now.friday?
  end

  def run
    exit! "YOU DO IT!!!", help: true, error: true if the_friday?
  end
end
```

STDERR may be written:

```
YOU DO IT!!!

the-friday

Don't execute it on Friday the 13th.
```

### With at_exit Handlers

exit! internally calls the standard `exit` method. So you can make a combination of exit! and `at_exit` handlers.

```crystal
class FinallySmile < Cli::Command
  def run
    puts ":("
    exit!
  end
end

at_exit { puts ":)" }

FinallySmile.run
```

Output:

```sh
$ finally-smile
:(
:)
```

## error!

The error! method is similar to exit!, however the error option is true as default.

These lines are equivalent:

```crystal
exit! error: true
exit! code: 1
error!
error! code: 1
```

## help!

The help! method is similar to exit!, however the help option is true as default.

If a message is specified, the error option is true by default. So,

```crystal
help! "bye!"
```

is equivalent to

```crystal
exit! "bye!", help: true, error: true
```

not

```crystal
exit! "bye!", help: true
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