## Integration with optarg

Crystal CLI integrates its APIs with [optarg](https://github.com/mosop/optarg). optarg is a library for parsing command-line options and arguments.

Once you define a command class, the class automatically have an optarg's model class that is named *Options*. You can define options and arguments inside the Options class.

```crystal
class Smile < Cli::Command
  class Options
    bool "--say-hello"
  end
end
```

To access parsed values in a running context, use the following methods:

* options
* args
* named_args
* nameless_args
* parsed_args
* unparsed_args

These methods are proxy methods and internally invoke the corresponding optarg's API methods. The method names are the same as the optarg API.

```crystal
class Smile < Cli::Command
  class Options
    bool "--say-hello"
  end

  def run
    print "hello " if options.say_hello?
    puts ":)"
  end
end

Smile.run %w(--say-hello)
```

This prints:

```
hello :)
```

### Accessing a Command Instance

You can access a command instance in the optarg's contexts with the `command` method.

```crystal
class Smile < Cli::Command
  class Options
    on("--say-hello") { command.say_hello }
  end

  def say_hello
    print "hello "
  end

  def run
    puts ":)"
  end
end

Smile.run %w(--say-hello)
```

This prints:

```
hello :)
```