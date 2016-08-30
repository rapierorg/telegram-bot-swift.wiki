# Setting up development environment

## Developing using Xcode

Download and install Xcode 7.3.1 from App Store.

Install `Swift 3.0 DEVELOPMENT-SNAPSHOT-2016-08-26-a`:

* Download a .pkg installer from [swift.org](https://swift.org/download/#snapshots)
* Run `swift-DEVELOPMENT-SNAPSHOT-2016-08-26-a-osx.pkg`

Run Xcode. Make sure that the correct snapshot is selected in `Xcode -> Toolchains`:

<img src="img/toolchain.jpg" width=664>

[[Next: Building and running the example projects|examples]]

## Developing from console

Install `Swift 3.0 DEVELOPMENT-SNAPSHOT-2016-06-20-a` by using [swiftenv](https://github.com/kylef/swiftenv) or by following instructions on [swift.org](https://swift.org).

Install swiftenv:

```bash
brew install kylef/formulae/swiftenv
echo 'if which swiftenv > /dev/null; then eval "$(swiftenv init -)"; fi' >> ~/.profile
source ~/.profile
```

Install the snapshot and make it the default:

```bash
swiftenv install DEVELOPMENT-SNAPSHOT-2016-08-26-a
swiftenv global DEVELOPMENT-SNAPSHOT-2016-08-26-a 
```

Run `swift --version` to make sure Swift 3.0 is installed:
```bash
Apple Swift version 3.0-dev (LLVM 752e1430fc, Clang 3987718dae, Swift 36739f7b57)
Target: x86_64-apple-macosx10.9
```

[[Next: Building and running the example projects|examples]]