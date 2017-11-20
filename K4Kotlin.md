K4Kotlin's core module includes many extension functions which helps reduce boilerplate code and increases readability and productivity.



> This documentation is in progress



Functions are listed below:

### Collections

| Method                      | Description                              | Example                               |
| --------------------------- | ---------------------------------------- | ------------------------------------- |
| addIfNew(element)           | Adds an element to the list if it does not currently present in the list | `myList.addIfNew(5)`                  |
| doIfContained(element) {  } | Performs some action on element if element is present in the list | `myList.doIfContained(5) { count++ }` |

