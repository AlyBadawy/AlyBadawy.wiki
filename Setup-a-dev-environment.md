This is my playbook for setting up a web development on my MacOS computer (Apple Silicone M1), as of 04/19/2022
***

### Installing Homebrew

To install homebrew, open you terminal and issue the following command:

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

This will check if you have Xcode Command line tools installed on your computer or not (it will not be installed if this is a clean MacOS installation), and will the install homebrew on your computer.

Once the installation is complete, issue the following commands:

    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/[your-user-name]/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"

This will add homebrew to your zsh profile script, and initialize it for use in this session.

***

### Setting up iTerm2

#### Install iTerm2 using homebrew:
Once you finish [[installing homebrew]], you should install iTerm2 and use it instead of the default Terminal installed on your MacOS.

To do so, issue the following command:

    brew install --cask iterm2

**_Configure iTerm2_**
