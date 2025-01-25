First, if you have not written any code on your Mac before, there are some pre-steps to follow:

- Open up a terminal and run `xcode-select --install`.
- Then run `xcode-select -p` to see the install location and confirm it was installed.
- Install [Homebrew](https://brew.sh) Package Manager for macOS by running the script provided on the homepage.
    - Run `brew help` to get started or see [docs.brew.sh](https://docs.brew.sh) to learn more.
  
- After the installation completes, run the commands provided above in your terminal to add Homebrew to your PATH. E.g.    
`(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/carrie/.zprofile` & 
`eval "$(/opt/homebrew/bin/brew shellenv)"`

- To prevent analytic collection (learn more at https://docs.brew.sh/Analytics): `brew analytics off`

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

In this repo, we will use option 2, the `rbenv` version manager on macOS. However, ASDF is a another popular choice, see [Getting Started with ASDF](https://asdf-vm.com/guide/getting-started.html) to learn more.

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

**NOTE: Both must haves are deprecated as of 2023-10-22, and the replacement, Ruby LSP is buggy and crashes. 🤷‍♀️**

Must haves:
- Search for "ruby" (by Peng Lv) in the [VS Code Extension Gallery](https://code.visualstudio.com/docs/editor/extension-gallery) and install it!
- Next, search for "code runner" (by Jun Han) and install that extension.

Nice to haves:
- Search for "winter is coming" theme (by John Papa) to change the look-n-feel of vscode. You can install and "Set color theme" you like.
- Next, search for "material icon theme" (by Philipp Kief) and install, then "Set icon theme" to material.

> The PATH is a collection of folders/directories where your command-line application (like Terminal or PowerShell) looks for software.

- Last, add VSCode to your system PATH, so that you can open a file/folder with VSCode on any directory (could have already been done w/initial install of VSCode, but just in case if not).
    - Open up Visual Studio Code
    - Press the keyboard shortcut **Cmd + Shift + P** (macOS) or Ctrl + Shift + P (Windows) to bring up the Command Palette.
    - The Command Palette is like a mini-Terminal specifically for VSCode. We can use it to issue instructions to the text editor. It consists of an input.
    - Keep the opening **>** bracket and search for the text **Shell Command**. As you type, the list of commands will filter to those that match your search term.
    - Look for the option **Shell Command: Install 'code' command in PATH**. You can use your arrow keys to navigate to the option if it is not the first choice.
    - Once the option is highlighted, press **Enter**. VSCode should add its installation directory to the PATH.
    - Moving forward, if you are using your Terminal/PowerShell, you can open VSCode in any directory/project with the command **code**.
    - **code** is the name of the program and the **dot** indicates "the current directory". Type `code .` to "open the current folder with the VSCode" to see the files and folders within the IDE.