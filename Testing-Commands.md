Crystal CLI provides several features to test commands without building individual binary executables.

## Setting the Testing Environment

To use the testing features, set the CRYSTAL_CLI_ENV environment variable to `test`.

```crystal
ENV["CRYSTAL_CLI_ENV"] = "test"
```

## Testing Explicit Exits

In the test environment, the exit! method does not actually exits. Instead, it returns a Cli::Exit exception. You can get informational values from the exception and test the values.

A Cli::Exit object has the following methods:

* success? : tests if an exit code is 0
* error? : tests if an exit code is other than 0
* message : returns an output message
* code : returns an exit code

```crystal
require "cli"

ENV["CRYSTAL_CLI_ENV"] = "test"

class Smiley < Cli::Command
  def run
    exit! ":)"
  end
end

exit = Smiley.run
exit.success? # true
exit.error? # false
exit.message # :)
exit.code # 0
```

### Spec Helper

Cli::Spec::Helper provides the `exit_command` matcher for testing explicit exits with crystal spec.

```crystal
require "spec"
require "cli"
require "cli/spec"

ENV["CRYSTAL_CLI_ENV"] = "test"

class Smiley < Cli::Command
  def run
    exit! ":("
  end
end

module SmileySpec
  include Cli::Spec::Helper

  it "works" do
    Smiley.run.should exit_command(output: ":)")
  end
end
```

Output:

```
$ crystal spec test.cr
F

Failures:

  1) works
     Failure/Error: Smiley.run.should exit_command(output: ":)")

       Unmatched output.
         expected:
           :)
         got:
           :(

     # test.cr:17

Finished in 1.49 milliseconds
1 examples, 1 failures, 0 errors, 0 pending
```

exit_command has the following named arguments:

* output: A String or Regex value that is an expected output message. If nil or not specified, the test is omitted.
* error: A String or Regex value that is an expected error output message. If nil or not specified, the test is omitted.
* code: An Int32 value that is an expected exit code. If nil or not specified, the test is omitted.

## Testing Outputs

In the test environment, the :out and :err IOs of a command IO are newly created Cli::Ios::Pipe objects, not the standard IOs. So you can read the pipe objects to get the output without capturing the standard IOs.

For more information about the command IO, see [[The Command IO]].

```crystal
require "spec"
require "cli"

ENV["CRYSTAL_CLI_ENV"] = "test"

class Smiley < Cli::Command
  def run
    puts ":("
  end
end

module SmileySpec
  include Cli::Spec::Helper

  it "works" do
    Smiley.run do |cmd|
      cmd.out.gets_to_end.should eq ":)\n" # => NG
    end
  end
end
```