# API introduction

## Sync and async methods

Most API methods have two versions: synchronous and asynchronous. They are distinguished by their suffix, for example: `respondSync` and `respondAsync`.

**Synchronous** methods block the execution until the method is completed.

**Asynchronous** methods accept an optional completion handler which will be called when the method is completed.

For example, to send two messages to user guaranteeing the order in which they arrive you can do either:

```swift
bot.respondSync("Message 1") // blocks until the message is sent
bot.respondSync("Message 2")
```

or

```swift
bot.respondAsync("Message 1") {
    bot.respondAsync("Message 2")
}
// execution continues immediately
```

Second example is better because server can process and respond to other messages and won't block waiting for confirmation.

Completion handler is called on the main thread by default.

For simplicity, it's possible to synchronously process messages, but respond asynchronously to avoid blocking the processing of next message. So, a typical bot main loop looks like this:

```swift
while let command = bot.nextCommandSync() {
    bot.respondAsync("Hi \(bot.lastMessage.from.firstName)! You said: \(command).\n")
}
```

[Parsing the commands](parsing_commands)
