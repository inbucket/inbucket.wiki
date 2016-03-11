# Installing Inbucket with Homebrew

Inbucket is not (yet) part of Homebrew, so some extra steps are required to install the formula first.

## Installation

    curl -L -o inbucket.rb https://raw.githubusercontent.com/jhillyerd/inbucket/feature/brew/etc/homebrew/inbucket.rb
    mv inbucket.rb /usr/local/Library/Formula/
    brew install --HEAD inbucket

## Running

Please follow the steps printed in the Homebrew Caveats output, under *To have launchd start inbucket at startup*, then:

    cat /usr/local/var/log/inbucket.log

Confirm Inbucket started, you should see `[INFO ]` statements, but no `[ERROR]` ones.

## Send Test Message

Run `telnet localhost 2500` and paste the following into your terminal:

    HELO localhost
    MAIL FROM:<a.wiki@github.com>
    RCPT TO:<friend@anywhere.com>
    DATA
    From: a.wiki@github.com
    To: friend@anywhere.com
    Subject: Test Message
    
    This is a test message from the command line.
    .
    QUIT

(you may need to press return to transmit the final QUIT)

Check that "friend" received your message: <http://localhost:9000/mailbox?name=friend>

## Shutdown

    sudo launchctl unload /Library/LaunchDaemons/homebrew.mxcl.inbucket.plist

## Removal

    sudo rm /Library/LaunchDaemons/homebrew.mxcl.inbucket.plist
    brew uninstall inbucket
    rm /usr/local/etc/inbucket.conf
    sudo rm /usr/local/var/log/inbucket.log
    sudo rm -rf /usr/local/var/inbucket
    rm /usr/local/Library/Formula/inbucket.rb
    
