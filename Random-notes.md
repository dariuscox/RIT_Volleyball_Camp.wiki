* How will I handle users, will I use aws cognito, maybe a lambda authorizer?? need to research
* using us east 2

**Pyenv Installation**

```
# Install Homebrew if it isn't already available
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" 
# Install pyenv
brew install pyenv 
# Add pyenv initializer to shell startup script
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile 
# Reload your profile
source ~/.bash_profile
```