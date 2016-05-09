# Setting up development environment

## X-code

If you plan using X-code, version 7.3 or later is recommended.

## Installing Swift

Install `Swift 3.0 DEVELOPMENT-SNAPSHOT-2016-04-12-a` by using [swiftenv](https://github.com/kylef/swiftenv) or by following instructions on [swift.org](https://swift.org).

One of possible ways to do this is described below:

```bash
brew install kylef/formulae/swiftenv
echo 'if which swiftenv > /dev/null; then eval "$(swiftenv init -)"; fi' >> ~/.profile
source ~/.profile
```

Install the snapshot:

```bash
swiftenv install DEVELOPMENT-SNAPSHOT-2016-04-12-a
```

Optionally, make it the default:

```bash
swiftenv global DEVELOPMENT-SNAPSHOT-2016-04-12-a 
```

Or run this command in your project's directory:
```bash
swiftenv local DEVELOPMENT-SNAPSHOT-2016-04-12-a 
```
This sets the local application-specific Swift version by writing the version to a .swift-version file in the current directory. It overrides global version.

Next: [Creating a new bot](newbot)