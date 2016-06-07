#Storing Data in SQLite Database

To store data collected by the chatbot, there needs to be a database to get/store the data. 
   
First, follow this [tutorial](http://www.tutorialspoint.com/sqlite/sqlite_installation.htm) describing how to install SQLite.  
  
Now download the [SQLite DB browser](http://sqlitebrowser.org/). 
   
Select "new database"(top left):  
![](https://github.com/sqlitebrowser/sqlitebrowser/raw/master/images/sqlitebrowser.png)  

***

To setup connection to the database from the chatbot, add the following to `package.swift`:  
```swift
.Package(url: "https://github.com/zmeyc/SQLite.swift.git", majorVersion: 0)
```  
It should now look something like this:
```swift
import PackageDescription

let package = Package(
    name: "YOUR_BOT_NAME",
    dependencies: [
                      
        .Package(url: "https://github.com/zmeyc/telegram-bot-swift.git", majorVersion: 0),
        .Package(url: "https://github.com/zmeyc/SQLite.swift.git", majorVersion: 0)
    ]
)
```  
* Now navigate to project folder of the bot in terminal and run `swift build`  
* After this run `swift build -X`, this will generate an XCode project in the bot directory.  
* Check in the dependencies folder to ensure that `SQLite` and `CSQLite` are installed.  

***
* In the top bar of XCode, make sure the project with the terminal icon is selected otherwise the bot will not run.  
* Now select the blue icon in the hierarchy with your bot name.  
* In the top right of the page select the menu icon.  
* Now select the `SQLite` target.  
* Select build settings and search "import paths", which should show up under "Swift Compiler- Search Paths"  
* Double click "import paths" and hit the + icon.  
* Paste in `Packages/SQLite.swift-0.10.3/Sources/CSQLite` when the text input shows up.  
* Now hit enter/return.  
* To connect to the database, `import SQLite` at the beginning of `main.swift`, then   
```swift
let db = try Connection("/path/to/db")
```

