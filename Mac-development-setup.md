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

agree to licenses and install whatever it wants to be installed. I had to install Android SDK Build-tools 19 (that's what cordova told me)

edit ~/.bash_profile

    export ANDROID_HOME=/opt/adt-bundle-mac-x86_64-20140321/sdk
    ANDROID_TOOLS=$ANDROID_HOME/tools/:$ANDROID_HOME/platform-tools
    export PATH=$ANDROID_TOOLS:$PATH

### tools for mobile app development
    
    npm install -g bower
    npm install -g grunt
    npm install -g cordova

