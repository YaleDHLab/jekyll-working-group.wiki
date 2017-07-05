# Install `rbenv`

## For Macports

Assuming Macports is already installed ...
https://trac.macports.org/wiki/howto/RubyOnRails

```
sudo port install rbenv ruby-build
RUBY_CONFIGURE_OPTS="--with-openssl-dir=/opt/local" rbenv install 2.4.1
# ^^ wait a long time
```

## With Homebrew

install homebrew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

install rbenv
```
brew install rbenv
rbenv init
source ~/.bash_profile
```

# Once you have `rbenv` via Macports or Homebrew
initialize local repository using rbenv 2.4.1
```
rbenv install 2.4.1
rbenv local 2.4.1
```

install jekyll
```
gem install jekyll
```

_You may need to install `bundler` declaratively_
```
gem install bundler
```

start new jekyll project
```
jekyll new PROJECT_NAME
```

change into project directory
```
cd PROJECT_NAME
```

install bundles
```
bundle install
```

run server
```
jekyll serve
```

(Use ctrl+C on a Mac to kill the server, or open a new tab or window in your shell environment in order to do the next thing.)

create a new jekyll theme
```
jekyll new-theme THEME_NAME
```