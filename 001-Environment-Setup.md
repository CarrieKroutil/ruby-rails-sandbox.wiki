First, if you have not written any code on your Mac before, there are some pre-steps to follow:

- Open up a terminal and run `xcode-select --install`.
- Then run `xcode-select -p` to see the install location and confirm it was installed.
- Install [Homebrew](https://brew.sh) Package Manager for macOS by running the script provided on the homepage.
  
``` terminal
After the installation completes, run these two commands in your terminal to add Homebrew to your PATH:    
    (echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/carrie/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"

To prevent analytic collection (learn more at https://docs.brew.sh/Analytics):
    brew analytics off
```

- Then run `brew` to see options and confirm it is installed.

**Git**: Download and install Git - https://git-scm.com/. Or use Homebrew - `brew install git`

- Check success: `git --version`.
- Inform git of the user to perform tasks:
    - `git config --global user.name "NameHere"`
    - `git config --global user.email "NameHere@gmail.com"`

**IDE**: Download and install VSCode - https://code.visualstudio.com/download. Or use Package Manager [script](https://formulae.brew.sh/cask/visual-studio-code) - `brew install --cask visual-studio-code`.

## Ruby Version Manager

There are options for getting things installed, so choose your adventure!

1. Install Ruby and Rails directly on your machine.
2. Install a [version manager](https://www.ruby-lang.org/en/documentation/installation/#managers), and then use that to install one or more versions and to toggle between versions as needed.
3. Install nothing locally, and just use a cloud setup. E.g. AWS --> Cloud9. See a [demo here](https://gorails.com/episodes/aws-cloud9-ruby-on-rails-development) and [cost here](https://aws.amazon.com/cloud9/pricing/).

In this repo, we will use option 2, the `rbenv` version manager on macOS.

Ready to get started? Use Homebrew to install the [rbenv](https://github.com/rbenv/rbenv#readme) package by following:

- Run in terminal `brew install rbenv ruby-build`.
- Then run `rbenv init` to confirm it installed.

Another noob step is to create a `~/.zshrc` file on your macOS.

- Run in terminal `touch ~/.zshrc` to create the file or nothing will happen if it already exists.

Great, now it is important to update that file with an instruction to always use our new rbenv package on startup.

- Run in terminal `open ~/.zshrc -e` to open file in default text editor.
- Paste the eval line from the `rbenv init` output to to always use on startup: `eval "$(rbenv init - zsh)"`

# Ruby Install

Install the latest version of Ruby, but first we need to identify the latest version. 

- Run in terminal `rbenv install -L` to list out versions.
- Then run `rbenv install 3.2.2` or whatever the # is for you.
- Last, run `rbenv global 3.2.2` to always use with commands.
- Run `ruby -v` to see the active version.

# VSCode Extensions & Settings

Must haves:
- Search for "ruby" (by Peng Lv) in the [VS Code Extension Gallery](https://code.visualstudio.com/docs/editor/extension-gallery) and install it!
- Next, search for "code runner" (by Jun Han) and install that extension.

Nice to haves:
- Search for "winter is coming" theme (by John Papa) to change the look-n-feel of vscode. You can install and "Set color theme" you like.
- Next, search for "material icon theme" (by Philipp Kief) and install, then "Set icon theme" to material.