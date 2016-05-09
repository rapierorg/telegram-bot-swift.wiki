# Parsing the commands

## Ignoring commands addressed to other bots in group chats

For fetching the commands, use `bot.nextCommandSync()` helper method.
It will set bot.lastMessage to last fetched message and return the processed command.

> When instance of TelegramBot class is constructed, it issues `/getMe` request and fetches the bot's name. This name is then used to distinguish this bot's commands from other bots in group chats.

If user sends `/command@name_of_bot more text` command, `bot.nextCommandSync()` will return `/command more text`.

## Constructing the router

Router maps commands to their handler functions. If you don't want to simply ignore the text which router didn't match (and you probably don't), pass a partialMatchHandler to it:


```swift
let router = Router(partialMatchHandler: controller.partialMatchHandler)
```

In partial match handler tell the user that his input was ignored:

```swift
    func partialMatchHandler(unmatched: String, args: Arguments, path: Path) {
        bot.respondAsync("Part of your input was ignored: \(unmatched)")
    }
```

So, for example, if we have a command `swap` which expects two arguments, but user types: `/swap aaa bbb ccc`, he will see: 
```
bbb aaa
Part of your input was ignored: ccc
```

## Adding paths to router

Any bot typically processes at least these 4 commands:

```swift
router.addPath([Command("start")], controller.start)
router.addPath([Command("stop")], controller.stop)
router.addPath([Command("help")], controller.help)
router.addPath([Command("settings")], controller.settings)
```

First argument is a token. `Command` is a special token, which works differently in private and group chats.

* In private chats slash is optional. `Command("start")` matches `/start` as well as `start`.
* It group chats it only matches `/start`.

If you don't want optional slash in private chat, pass an option to Command:

```swift
router.addPath([Command("mycommand", slash: .Required)], controller.myHandler)
```

## Commands with arguments

Words can be captured and then processed by using a `Word` token.

```swift
router.addPath([Command("process_word"), Word("argument_name")], controller.processWord)
```

Controller's method can look like this:

```swift
class Controller {
    func processWord(args: Arguments) {
        let word = args["argument_name"].stringValue
        respondAsync("You said: \(word)")
    }
```

To capture one or more words, use `Word("name")+`.

To capture zero or more words, use `Word("name")*`.

In handler, process the array of words:

```swift
let words = args["name"].stringArrayValue
for word in words { ... }
```

There's also `RestOfString("name")` token which captures rest of string as a single string.

## Handler functions

Any function, class method or a closure can be used as a handler.

The following signatures are supported:

```swift
() -> ()
```
Simple handler. Treats the command as processed.

```swift
() -> Bool
```
Cancellable handler. Return `true` if the command was processed, `false` to continue matching other rules.

```swift
(args: Arguments) -> ()
(args: Arguments) -> Bool
```
Handler taking the captured arguments. Extract arguments by name or by index: `let v = args["name"]` or `let v = args[0]`.

```swift
() throws -> ()
() throws -> Bool
(args: Arguments) throws -> ()
(args: Arguments) throws -> Bool
```
Throwing versions of the above. These just pass the exception to the top. Surround `router.processCommand` with `do {} catch {}` if you use them.

More details are available in Router's documentation (to be done, please check the SDK source).

[[Back to Wiki Home|home]]