## Integration with optarg

Crystal CLI integrates its APIs with [optarg](https://gibhub.com/mosop/optarg). optarg is a library for parsing command-line options and arguments.

Once you define a command class, the class automatically have an optarg's model class that is named *Options*. You can define options and arguments inside the Options class.

```crystal
class Smile < Cli::Command
  class Options
    bool "--say-hello"
  end
end
```

To access values that are parsed by optarg, a command instance has accessor methods as same as the optarg's API.

```crystal
class Smile < Cli::Command
  class Options
    bool "--say-hello"
  end

  def run
    puts "hello" if options.say_hello?
    puts ":)"
  end
end

Smile.run %w(--say-hello)
```

This prints:

```
hello
:)
```



The `Options` class is used to define command-line options and arguments.

For example:

```crystal
class PlaySong < Cli::Command
  class Options
    arg "title", required: true
    bool "--repeat", not: "--Repeat", default: true
    array "--genre"
  end
end
```

`Options` inherits the `Optarg::Model` class provided from the *optarg* parser library. For more information about optarg, see the  [README](https://github.com/mosop/optarg).

Crystal CLI provides the proxy methods calling the corresponding optarg's API methods for accessing options and arguments. The following table shows how the methods are mapped.

| Crystal CLI | optarg |
| :-- | :-- |
| Cli::CommandBase#options | Optarg::Model#options
| Cli::CommandBase#args | Optarg::Model#args
| Cli::CommandBase#named_args | Optarg::Model#named_args
| Cli::CommandBase#nameless_args | Optarg::Model#nameless_args
| Cli::CommandBase#parsed_args | Optarg::Model#parsed_args
| Cli::CommandBase#unparsed_args | Optarg::Model#unparsed_args

So, you can access to options and arguments easily in a command's scope.

```crystal
class Command < Cli::Command
  class Options
    arg "arg"
    string "-s"
    terminator "--"
  end

  def run
    puts args.arg
    puts options.s
    puts unparsed_args[0]
  end
end

Command.run %w(foo -s bar -- baz)
```

This prints:

```
foo
bar
baz
```

