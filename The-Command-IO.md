A *command IO* is a Cli::IoHash object that is a terminal for reading and writing outputs and created for each command instance.

A command IO contains named IO objects. So you can get a target IO object by a name.

By default, the following named IOs are automatically set:

* :out : STDOUT. In the test environment, a Cli::Ios::Pipe object.
* :err : STDERR. In the test environment, a Cli::Ios::Pipe object.

To access a command IO in a running context, use the #io method. To access a named IO, call the command IO's [] method with a child name.

```crystal
class Smiley < Cli::Command
  def run
    io[:out].puts ":)"
  end
end

Smiley.run # prints ":)" to STDOUT
```

## Helper Methods

For convenience, there are the following methods to read and write outputs using command IOs:

* #puts
* #print
* #out
* #err

### #puts and #print

Are delegated to call the puts and print methods of an :out IO.

``crystal
class Smiley < Cli::Command
  def run
    puts ":)" # equivalent to io[:out].puts ":)"
  end
end
```

### #out

Gets an :out IO.

``crystal
class Smiley < Cli::Command
  def run
    out.puts ":)" # equivalent to io[:out].puts ":)"
  end
end
```

### #err

Gets an :err IO.

``crystal
class Smiley < Cli::Command
  def run
    err.puts ":(" # equivalent to io[:err].puts ":("
  end
end
```