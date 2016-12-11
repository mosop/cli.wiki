A *command IO* is a Cli::IoHash object that contains named IO objects and is created for each command instance.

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

For convenience, there are the following methods to access named IOs:

* #puts
* #print
* #out
* #err

### #puts and #print

Are delegated to call the puts and print methods of an :out IO.

```crystal
class Smiley < Cli::Command
  def run
    puts ":)" # equivalent to io[:out].puts ":)"
  end
end
```

### #out

Gets an :out IO.

```crystal
class Smiley < Cli::Command
  def run
    out.puts ":)" # equivalent to io[:out].puts ":)"
  end
end
```

### #err

Gets an :err IO.

```crystal
class Smiley < Cli::Command
  def run
    err.puts ":(" # equivalent to io[:err].puts ":("
  end
end
```

## Setting Custom Named IOs

You can append your own named IO to a command IO.

```crystal
class SmileLog < Cli::Command
  on_initialize do |cmd|
    cmd.io[:smiles] = File.open("/path/to/smiles", "w+")   
  end

  def run
    io[:smiles].puts ":)"
  end
end
```