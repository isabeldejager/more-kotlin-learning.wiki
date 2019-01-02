# Strings
<br/>
A String is like an Array of chars, and single elements can be accessed by using the indexing operators [ ]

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

## String Templates

This method makes it possible to include expression in Strings by using the $ sign

```kotlin
  var name = "Cat"
  println("The name is $name")
```

Use the ${...} sign to include expressions where ... can be replaced with expressions

```kotlin
  var value = 20
  println("$value + 2 = ${value + 2}")
```

To be able to format the String the Java method should be used

```kotlin
  val decimalValue = 5.89932
  println("The decimal value rounded to two places are: %.2f".format(decimalValue))
```

**String Interpolation** – Strings are constructed using a combination of String, variables, constants, expressions and functions the $ character are used to accomplish this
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

<br/>

**Raw Strings**

Surround the String by three double quotes """

Raw Strings make it easier to enter long formatted text

Raw Strings does not support escape sequences

Use ${"$"} to be able to print the dollar sign or include other expressions and escape sequences

The ``trimMargin()`` and ``trimIndent()`` functions can be used to format the raw Strings

```kotlin
  val rawString = """fgd
        |dd
        |  ff
        |rr
        |  e
        |  ${"$"}
        |  ${"\ttabbed"}
        |
    """.trimMargin()
```
<br/>

## String Class functions

The String class include a lot of functions which can be looked up when needed