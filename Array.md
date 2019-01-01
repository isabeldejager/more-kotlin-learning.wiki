# Kotlin Arrays
<br/>
Arrays do have limitations and it might be better to use List and MutableList

Still arrays can perfectly fit and be efficient in some situations

Some of Array's **Limitations** are:

* It cannot be resized

* It is **_invariant_**

<br/>

## To create Array
```kotlin
  var myArray = arrayOf(7, 2, 6)
```

The Array get and set functions are mapped to the [ ] operators
You can write:
```kotlin
  val y = myArray[0]
  myArray[0] = 8
```
or
```kotlin
  val y = myArray.get(0)
  myArray.set(0, 8)
```

For **primitive types** it is more efficient to use:

    byteArrayOf, intArrayOf, shortArrayOf, longArrayOf, booleanArrayOf, charArrayOf, floatArrayOf, doubleArrayOf

The elements in these arrays are **_raw types not boxed_**

Arrays of objects can be created, this is a simple example
```kotlin
  class SimpleClass(val x : Int) {
    var property = x
  }

  var myArray = arrayOf(simpleClass(7), simpleClass(2), simpleClass(6))
```


More ways to initialize arrays, this methods is helpful to create **large arrays**

Use a **factory function** to create an Array of nullable types with all values initialized to null
```kotlin
  var myArray = arrayOfNulls<Int>(100)
```
Use the **Array constructor** it takes two parameters, the size and a function to initialize the values

example 1:
```kotlin
  var myArray = Array(100) { i -> i * 2 }
```
example 2:
```kotlin
  var myArray = Array(100) { 0 }
```
example 3:
```kotlin
  var myArray = Array(100, { i -> simpleClass(i) })
```
<br/>

## Array Manipulation
The Array class has a lot of methods that can be used for **manipulation**

The forEach and forEachIndexed functions can also be used to loop through the array

```kotlin
  myArray.forEach { i -> println(i) }
```
or use a for loop
```kotlin
  for (i in myArray.indices) {
    println(myArray[i])
  }
```

``lastIndex`` is a property that will return the array's last index

``asList()`` is an extension function that returns a list that wraps the original array

