# Windows Setup

## Common Tools
For the most part, Node and NPM are going to be used extensively for Ionic and Cordova.
Once installed, you should have access to both node and npm from your command line.

## iOS
> The iOS SDK does not run on Windows, so nothing to do here. Still want to build for iOS, though? Check out Package, part of the Ionic Cloud.

## Java JDK
We’ll need to download and install the Java JDK from [their website](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

## Android SDK
Download Android Studio and go through the installer and set up the IDE. It should print out a location for where the Android SDK gets installed. Copy this down for future use.

If you don’t want to download Android Studio you can just download the Android SDK files for [Windows here (Command line tools only)](https://developer.android.com/studio/index.html#downloads)

Next, inside the new **`SDK`** location, we’ll run **`tools/android`** to open the Android SDK Manager. We’ll want to install:

Android Platform SDK for your targeted version of Android
Android Platform-Tools
Android SDK build-tools version 19.1.0 or higher
Android Support Repository (found under “Extras”)
Accept the license and let the packages install.

## Gradle
If you install the Android SDK without ANdroid Studio you have to install Gradle seperatly. Download Gradle from the [offical Gradle website](https://gradle.org/) 

> Manual Install for windows https://gradle.org/install/#manually