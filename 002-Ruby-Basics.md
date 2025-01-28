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

# Rails Console Apps & Tools 

Ruby on Rails comes with several built-in console applications and tools to interact with your application, manage data, debug issues, and perform maintenance tasks. Here are the key types of console apps and tools available in Rails:

## Rails Server

In terminal, run `rails server` or `rails s`.
This command starts the local Puma web server to run and test your app locally.

Key Features:

Starts your Rails app on a local port (default: http://localhost:3000).
Allows live testing of your app in a browser or via API tools like Postman.

You can specify environments: `rails server -e production`


## Rails Console

The Rails Console is an interactive shell for working with your Rails application in real time. It loads the application environment, allowing you to interact with models, run queries, test methods, or debug code.

Key Features:

- Interact with ActiveRecord models (e.g., `User.all`, `Order.find(1)`).
- Test code snippets in the app context.
- Debug data or simulate changes in the database.
- Use `Rails.env` to verify the environment (development, production, etc.).

Pro Tips:

- Use `rails console --sandbox` to work in a temporary environment where changes won’t be saved.
- Add `pry` gem for enhanced console capabilities like syntax highlighting, better navigation, and history.

Open rails console: `bundle exec rails c` or `rails console` or just `rails c`.
Now the rails console should be open and ready to use.

## Rails DB Console

Use `rails dbconsole` to open a direct connection to your database, letting you interact with it using SQL commands.

Key Features:

- Query or modify data directly using SQL.
- Useful for debugging issues or verifying database configurations.

It supports different database backends:

- PostgreSQL
- MySQL
- SQLite

 Example: 
 
 ``` shell
 rails dbconsole # Opens the database console for the current environment.
 ```

To Quit for each type:

- For PostgreSQL: Type `\q` and press Enter.
- For MySQL: Type `exit` or `quit` and press Enter.
- For SQLite: Type `.exit` or `.quit` and press Enter.

## Quit server or console

- Cmd + k to clear terminal 
- Exit to reset env variables
- Q to quit prompt

Alternative Ways to Quit:

- Press CTRL + D (EOF - End of File). This works as a universal way to close the console.
- Press CTRL + C to interrupt the process and return to the shell.

## Rails Generator 

The Rails generator  (`rails generate` or `rails g`) creates boilerplate code for various components of your app.

Available Generators:

- Models: `rails g model User name:string age:integer`
- Controllers: `rails g controller Users`
- Migrations: `rails g migration AddAgeToUsers age:integer`
- Scaffold: `rails g scaffold Post title:string body:text`
- Mailer: `rails g mailer UserMailer`

You can also create custom generators for your app.

## Rails Rake Tasks

Rails uses Rake tasks (`rails <task>` or `rake <task>`) for running scripts to manage app functionality and maintenance. Common tasks include:

Database Management:- `
- `rails db:migrate`
- `rails db:seed`
- `rails db:setup`

Assets:
- `rails assets:precompile`

Testing:
- `rails test` or `rails spec` (if using RSpec)

Custom Tasks:
You can define custom Rake tasks in `lib/tasks/*.rake`.

## Rails Application Runner

The `rails runner` command lets you execute arbitrary Ruby code in the context of your Rails application.

``` shell
rails runner "puts User.first.name"
```

Use this for scripting tasks like data manipulation or triggering one-off operations.

## Rails Benchmarking Console

The `rails benchmarker` is not a direct console app but involves tools like `Benchmark` or `ActiveSupport::Benchmarkable` for analyzing the performance of Rails applications.

``` shell
rails runner "puts Benchmark.measure { User.all.to_a }"
```
## Rails Jobs Console

If you’re using Active Job or a background job processor (e.g., Sidekiq, Delayed Job, Resque), Rails provides tools to inspect, monitor, or retry jobs directly.

Example with Sidekiq:

``` shell
bundle exec sidekiq # Starts Sidekiq job console

```

## Rails Test Console

Rails provides testing support via the built-in MiniTest framework or RSpec. You can run tests from the console:

- Run all tests: `rails test`
- Run a specific test: `rails test test/models/user_test.rb`

If you're using RSpec: `rspec spec/models/user_spec.rb`

Note: Factorybot is used for ruby gem to create a fake user instance that persists in db
Works hand and hand w/RSPec 

## Third-Party Console Apps

Rails integrates seamlessly with gems that provide console tools. Some popular options include:

- Sidekiq Web UI: Monitor background jobs in your browser.
- Pry: A powerful alternative to IRB for better console debugging.
- Rails ERD: Generate Entity-Relationship Diagrams.
- Letter Opener: Test email functionality in a web-based console.
