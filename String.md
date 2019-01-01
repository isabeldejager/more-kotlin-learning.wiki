# Strings
<br/>
A String is like an Array of chars, and single elements can be accessed by using the [] operators

```kotlin
  var stringValue = "abc"
  println(stringValue[0])
```

Remember though that Strings are read only values, therefore the elements cannot be reassigned to

``stringValue[1] = "2"`` will not compile

but ``stringValue = "def"`` will assign a new value to stringValue variable

Sections of existing strings can be put together to create new Strings

use the ``substring([range])`` function which takes a range parameter and the + operator to accomplish this

```kotlin
  stringValue = stringValue.substring(0..1) + "xyz"
```

Strings can also be iterated over
```kotlin
  for (i in stringValue)
    print("$i..")
```
<br/>

## String Literals

Kotlin can use **escape sequences** in strings

The following escape sequences can be used:

``  \n  
  \r  
  \t 
  \b 
  \\  
  \"  
  \'  
  \$ ``

  ``\u0000`` can also be used where 0000 can be Unicode combinations 