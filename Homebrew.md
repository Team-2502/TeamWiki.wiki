# What Is Homebrew?
Homebrew is the missing package manager for macOS it installs the stuff you need that Apple didn’t.

# Installing Homebrew

[Download](https://gist.github.com/skyl/36563a5be809e54dc139) the script

Set YOUR_HOME in the script to `YOUR_HOME = '$HOME'`

Open Terminal and exicute the following commands

`mkdir $HOME/usr`

`mkdir $HOME/usr/local`

`echo 'export PATH=$HOME/usr/local/bin:$HOME:$PATH' >> ~/.bash_profile`

cd to the location of the script `cd $HOME/Downloads`

`chmod +x install.rb`

`./install.rb`

### Homebrew is now installed

[Original Source](https://superuser.com/a/881681/630696)