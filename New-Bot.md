# Creating a new bot

## Create the project

Create a directory for the project, we'll call the bot `todo-bot`:

```bash
mkdir todo-bot
cd todo-bot
swift package init --type executable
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

Try running `.build/debug/todo-bot`:

```bash
Hello, world!
```

## Create Xcode project

Working from command-line without autocomplete is not very convenient. To create Xcode project, run:

```bash
swift build -X
```

This will produce `todo-bot.xcodeproj`. Open it in Xcode and switch scheme to the bottom one:

<img src="img/scheme.jpg" width=419>

Build the project and run it.

## Create a simple bot

Edit `Sources/main.swift` to look like this:

```swift
import TelegramBot

let bot = TelegramBot(token: "TOKEN")

while let update = bot.nextUpdateSync() {
	if let message = update.message, let text = message.text {
		bot.sendMessageAsync(chat_id: message.from.id,
		                     text: "Hi \(message.from.first_name)! You said: \(text).\n")
	}
}

fatalError("Server stopped due to error: \(bot.lastError)")
```

Replace TOKEN with the token obtained from [BotFather](https://core.telegram.org/bots#6-botfather).

Run `swift build`. If there are no compilation errors, run `.build/debug/todo-bot`.

If you get `fatal error: Unable to fetch bot information`, verify that the token is correct.
Otherwise, the bot is ready to accept commands.

Find your bot in Telegram and send him something.

<img src="img/hello_bot.png" width=300>

Congratulations, you've just created a simple bot!

[[Next: API Introduction|API Intro]]