BSON Documents can be instantiated using multiple methods.

- Using an Array
- Using an ArrayLiteral
- Using a Dictionary
- Using a DictionaryLiteral
- Using JSON
- Using the binary representation of a Document

The literals have been covered in the [[previous page|The-basics]]

Now we'll cover the types of BSON and how to use them in a Document.

So let's create a struct:

```swift
import struct Foundation.Date
import BSON

struct User {
    let uniqueIdentifier: ObjectId
    let username: String
    let password: [UInt8] // Hashed
    let age: Int32 // Int32 on purpose
    let male: Bool
    let registrationDate: Date
}
```

This looks pretty simple for now. So let's instantiate it:

```swift
let user = User(uniqueIdentifier: ObjectId(), username: "Joannis", password: [0x00, 0x01, 0x02, 0x03, 0x04], age: 20, male: true, registrationDate: Date())
```

Now suppose we're trying to write this User to a database (like MongoDB). We'll need to convert the User Struct to a Document.

```swift
extension User {
    var document: Document {
        return [
            "_id": ~uniqueIdentifier,
            "username": ~username,
            "password": .binary(subtype: BinarySubtype.userDefined(0x80), data: password),
            "age": ~age,
            "male": ~male,
            "registrationDate": ~registrationDate
        ]
    }
}
```

Notice above that we are using a `prefix operator`, namely `~`. This is used to automatically generate a BSON Value from a recognised source. Any `String` will be converted to `BSON.Value.string`. Because any BSON `Value` is an enum.

The reason we chose an `Int32` for our age is because BSON differentiates Int32 and Int64. Any regular Swift `Int` will be seen as `Int64`.

As you also notice, we're not storing our password directly with the `~` operator. We're actually creating a BSON.Value (`.binary`) that we provide with a custom subtype. This subtype is `userDefined` to `0x80`.

[[Let's use some more complex features|Intermediate-Document-usage]]