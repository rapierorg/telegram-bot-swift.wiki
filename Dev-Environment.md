# Setting up development environment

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

Run `swift --version` to make sure Swift 3.0 is installed:
```bash
Apple Swift version 3.0-dev (LLVM 752e1430fc, Clang 3987718dae, Swift 36739f7b57)
Target: x86_64-apple-macosx10.9
```

## Xcode

If you plan using Xcode, version 7.3 or later is recommended.

[[Next: Building and running the example projects|examples]]