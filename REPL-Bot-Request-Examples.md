# REPL Bot Request Examples

* In real apps use `Async` versions instead.
* It is assumed that these variables were set:

```swift
let fromId: Int64 = <user id>;
let messageId: Int64 = <message id>;
```

## sendMessage

```swift
bot.sendMessageSync(fromId, "Hello")?.prettyPrint()

bot.sendMessageSync(fromId, "Hello", parameters: ["reply_to_message_id": messageId])?.prettyPrint() 
```
