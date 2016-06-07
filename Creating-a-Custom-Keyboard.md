# How to create a Custom Keyboard  
<img src="https://lh3.googleusercontent.com/27CWEFRuwXGSH1t3904Zu-yqkgvrhBa5kEYhLGnTO1wysAu5M-5m-bN-XHPAppq7ofN1_5sh=w1394-h1224-no" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="340" height="300" />  

***

A custom keyboard can only be activated in a router[...] function (as of v0.5.1):  

```swift
router["/start"] = { (context: Context) -> () in
    context.respondAsync("Hello there, \(context.message.from.first_name)! Nice to meet you!")
}
```
***

Add this code to the router function:
```swift
        let markup = ReplyKeyboardMarkup()
        context.respondAsync("Here is a keyboard", parameters: ["reply_markup": markup])
        let button1 = KeyboardButton()
        button1.text = "Any Text"
        let button2 = KeyboardButton()
        button2.text = "AnyText"
        markup.keyboardButtons = [ [ button1, button2 ] ]
        context.respondAsync("It's pretty cool", parameters: ["reply_markup": markup])
```
  

***
### Let's analyze this code  
```swift
        let markup = ReplyKeyboardMarkup()
        context.respondAsync("Here is a keyboard", parameters: ["reply_markup": markup])
```
This code is necessary and gives the user a custom keyboard
```swift
        let button1 = KeyboardButton()
        button1.text = "Any Text"
        let button2 = KeyboardButton()
        button2.text = "AnyText"
```
These lines of code can be played around with. Make your own text and add endless amount of buttons!
```swift
markup.keyboardButtons = [ [ button1, button2 ] ]
```
This can also be messed around with! This is the arrangement of your buttons! Currently it has 2 buttons side by side horizontally. Play around!


***

Now, play around and create awesome keyboards!  

Next: 
[Storing Data in SQLite Database](https://github.com/zmeyc/telegram-bot-swift/wiki/Storing-Data-in-SQLite-Database)