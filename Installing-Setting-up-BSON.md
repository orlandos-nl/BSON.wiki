With BSON we chose for the Swift Package Manager.

You can set up your own Swift project (if you don't have one yet) using the terminal.

First you'll create and enter a directory

`mkdir <MyProjectDirectory>` and `cd <MyProjectDirectory>`

- `swift package init` for a library
- `swift package init --type executable` for an executable

Then you can edit the `Package.swift` file.

By default it'll look like this:

```swift
import PackageDescription

let package = Package(
    name: "MyProject"
)
```

Which we'll add the BSON to:

```swift
import PackageDescription

let package = Package(
    name: "BSONTest",
    dependencies: [
        .Package(url: "https://github.com/OpenKitten/BSON.git", majorVersion: 3, minor: 5)
    ]
)
```

Then (if you're on macOS) you can run `swift package generate-xcodeproj` to generate an Xcode project.

[[So let's learn what BSON is|The-basics]]