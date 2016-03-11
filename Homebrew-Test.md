# Installing Inbucket with Homebrew

## Installation

    curl -L -o inbucket.rb https://raw.githubusercontent.com/jhillyerd/inbucket/feature/brew/etc/homebrew/inbucket.rb
    mv inbucket.rb /usr/local/Library/Formula/
    brew install inbucket
    

## Removal

    brew uninstall inbucket
    rm -f /usr/local/etc/inbucket.conf
    sudo rm -rf /usr/local/var/inbucket
