# Run Ruby Code

Write some ruby code to run:

1. Create a new file named `hello_world.rb`.
1. Add `puts "Hello World"` and save. Note, that the puts method outputs content to the screen.

## Via Code Runner

Code Runner is a VS Code plugin that allows developers to run snippets in different programming languages. This plugin was part of our VSCode setup in the previous section.

1. Press **Ctrl + Opt + N** on macOS to see the Code Runner panel and display the results of the run file.

## Via Terminal

The terminal allows us to use text commands to issue operations to our operating system.

1. To open up the terminal built into VSCode editor by clicking **Ctrl + Shift + `**
1. This opens up in the root folder, and you need to navigate to a sub folder if applicable via the `cd` command.
1. Type `ruby hello_world.rb` and press Enter to run and output results in the terminal.

## Via Interactive Ruby (irb)

Interactive Ruby is a temporary scratchpad that allows Ruby code to run within VSCode. This program is considered a `REPL` which stands for Read, Eval, Print, Loop. Any written code will be lost unless saved in a `.rb` file.

1. In a terminal window, type `irb` and press Enter.
1. Type `1 + 1` and press Enter.
    1. Output of `=> 2` should be shown as the evaluation of the line.
1. Type `exit` and press Enter to quit irb.

# Ruby Syntax and Methods

- puts - output with line break
- print - output without line break
- p - output more literally
