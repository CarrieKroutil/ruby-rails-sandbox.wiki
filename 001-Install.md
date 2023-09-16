There are options when it comes to getting things installed, so choose your own adventure!

1. Install Ruby and Rails directly on your machine.
2. Install a (version manager)[https://www.ruby-lang.org/en/documentation/installation/#managers], and then use that to install one or more versions and to toggle between versions as needed.
3. Install nothing locally, and just use a cloud setup. E.g. AWS --> Cloud9. See a [demo here](https://gorails.com/episodes/aws-cloud9-ruby-on-rails-development) and [cost here](https://aws.amazon.com/cloud9/pricing/).

# Setup

In this repo, we will be using the `rbenv` version manager on macOS.

First, if you have not written any code on your mac before, there are some pre-steps to follow:

- Open up a terminal and run `xcode-select --install`.
- Then run `xcode-select -p` to see the install location and confirm it installed.
- Install (Homebrew)[https://brew.sh/] by running the script provided on homepage.
- Then run `brew` to see options and confirm it installed.

Now that is out of the way, on to using Homebrew to install the [rbenv](https://github.com/rbenv/rbenv#readme) package.

- Run in terminal `brew install rbenv ruby-build`.
- Then run `rbenv init` to confirm it installed.

Another noob step is to create a `~/.zshrc` file on your macOS.

- Run in terminal `touch ~/.zshrc` to create the file or nothing will happen if it already exists.

Great, now it is important to update that file with an instruction to always use our new rbenv package on startup.

- Run in terminal `open ~/.zshrc -e` to open file in default text editor.
- Paste the eval line from the `rbenv init` output to to always use on startup: `eval "$(rbenv init - zsh)"`

## Ruby Install

Install the latest version of Ruby, but first we need to identify the latest version. 

- Run in terminal `rbenv install -L` to list out versions.
- Then run `rbenv install 3.2.2` or whatever the # is for you.
- Last, run `rbenv global 3.2.2` to always use with commands.
- Run `ruby -v` to see the active version.
