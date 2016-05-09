# Creating a new bot

Create a directory for the project, we'll call the bot `todo-bot`:

```bash
mkdir todo-bot
cd todo-bot
swift build --init
```

We now have the following project structure:

```bash
├── Package.swift
├── Sources
│   └── main.swift
└── Tests
```

Edit Package.swift to look like this:

```swift
import PackageDescription

let package = Package(
    name: "todo-bot",
    dependencies: [
        .Package(url: "https://github.com/zmeyc/telegram-bot-swift.git", majorVersion: 0)
    ]
)
```

Run `swift build`:

```bash
Cloning https://github.com/zmeyc/telegram-bot-swift.git
Resolved version: 0.2.1
Cloning https://github.com/IBM-Swift/SwiftyJSON.git
Resolved version: 6.0.0
Compiling Swift Module 'SwiftyJSON' (3 sources)
Compiling Swift Module 'TelegramBot' (46 sources)
Compiling Swift Module 'todobot' (1 sources)
Linking .build/debug/todo-bot
```