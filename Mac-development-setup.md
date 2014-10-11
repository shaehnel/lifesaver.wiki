nice guide http://blog.danielgempesaw.com/post/83809119400/getting-started-with-ionic-and-appium-for-a-new-android

### install java
type once into terminal

    java

and install the jdk

### setup Git client

used https://mac.github.com/

### homebrew and build tools
http://brew.sh/

then

    brew install maven
    brew install ant
    brew install npm

### android sdk

go to http://developer.android.com/sdk/. 
unzip and rename folder to `android`, then

    sudo mv android /opt
    /opt/android/sdk/tools/android 

agree to licenses and install whatever it wants to be installed. I had to install Android 4.4.2 API 19 (that's what cordova told me)

edit ~/.bash_profile

    export ANDROID_HOME=/opt/adt-bundle-mac-x86_64-20140321/sdk
    ANDROID_TOOLS=$ANDROID_HOME/tools/:$ANDROID_HOME/platform-tools
    export PATH=$ANDROID_TOOLS:$PATH

### tools for mobile app development
    
    npm install -g bower grunt cordova ionic

### verification

this should work

    ionic start todo blank
    cd todo
    ionic platform android

### ide

http://brackets.io/

### bash replacement
iterm2 + yadr
https://github.com/skwp/dotfiles

### couchdb
http://wiki.apache.org/couchdb/Installing_on_OSX 
- had to edit, /usr/local/Library/Formula/erlang.rb and add 
        
    depends_on :autoconf

- see https://github.com/Homebrew/homebrew-versions/commit/35669870fe7988691e7d9e6ec472a22b845f2869