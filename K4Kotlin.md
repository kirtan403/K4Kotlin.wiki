K4Kotlin's core module includes many extension functions which helps reduce boilerplate code and increases readability and productivity.



## Extension Functions



### Collections

| Method                      | Description                                                  | Example                            |
| --------------------------- | ------------------------------------------------------------ | ---------------------------------- |
| addIfNew(element)           | Adds an element to the list if it does not currently present in the list | [Click Here](#collections-example) |
| doIfContained(element) {  } | Performs some action on element if element is present in the list | [Click Here](#collections-example) |
| toggle(element)             | Element will be added to list if not present (returns true) and will be removed if already present in the list (returns false). | [Click Here](#collections-example) |



### Color

| Method                                    | Description                                                  | Example                                |
| ----------------------------------------- | ------------------------------------------------------------ | -------------------------------------- |
| Context.getColorCompat(colorRes)          | Get color from ContextCompat.getColor(context,color)         | `getColorCompat(R.color.red)`          |
| Context.getColorStateListCompat(colorRes) | Get color state list from ContextCompat.getColorStateList(context,color) | `getColorStateListCompat(R.color.red)` |



### Conversations

| Method             | Description       | Example        |
| ------------------ | ----------------- | -------------- |
| Context.pxToDp(px) | Converts px to dp | `pxToDp(24.0)` |
| Context.dpToPx(dp) | Converts dp to px | `dpToPx(16.0)` |



### Data-Binding

| Method                               | Description                              | Example                             |
| ------------------------------------ | ---------------------------------------- | ----------------------------------- |
| Activity.setBindingView(layoutResId) | Sets the activity content by calling DataBindingUtil.setContentView | [Click Here](#data-binding-example) |



### Drawable

| Method                                   | Description                              | Example                                  |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Context.getDrawableCompat( drawableResId) | Get drawable from ContextCompat.getDrawable(context,drawable) | `getDrawableCompat( R.drawable.ic_icon)` |
| Drawable.setTintCompat(color)            | sets tint of the drawable using DrawableCompat.setTint | `drawable.setTintCompat( Color.RED)`     |



### EditText

| Method                                   | Description                              | Example                         |
| ---------------------------------------- | ---------------------------------------- | ------------------------------- |
| EditText.value `property`                | Gets string with getText().toString() and sets string with setText() | [Click Here](#edittext-example) |
| EditText.setUppercaseTransformation()    | Sets Transformation to uppercase. Converts all lowercase letters typed to uppercase | [Click Here](#edittext-example) |
| EditText.setLowercaseTransformation()    | Sets Transformation to lowercase. Converts all uppercase letters typed to lowercase | [Click Here](#edittext-example) |
| EditText.addTextWatcher(afterTextChanged, beforeTextChanged, onTextChanged) | Accepts 3 text watcher methods with default empty implementation. Returns the TextWatcher added to EditText | [Click Here](#edittext-example) |



### Fragments

| Method                       | Description                              | Example                          |
| ---------------------------- | ---------------------------------------- | -------------------------------- |
| FragmentManager.transact { } | Runs a FragmentTransaction, then calls commit() for you. Just provide the logic in between. | [Click Here](#fragments-example) |



### Keyboard

| Method                  | Description             | Example          |
| ----------------------- | ----------------------- | ---------------- |
| Activity.hideKeyboard() | Hides the soft keyboard | `hideKeyborad()` |



### Log

| Method             | Description                              | Example              |
| ------------------ | ---------------------------------------- | -------------------- |
| Any.TAG `property` | Get the name of the current class. Useful while printing logs with `Log.d(TAG, "")` as it will automatically get the current class's name. | `Log.d(TAG, "test")` |
| Any.logD           | Logs current object as Debug log         | `obj.logD()`         |
| Any.logI           | Logs current object as Info log          | `obj.logI()`         |
| Any.logV           | Logs current object as Verbose log       | `obj.logV()`         |
| Any.logW           | Logs current object as Warning log       | `obj.logW()`         |
| Any.logE           | Logs current object as Error log         | `obj.logE()`         |
| Any.logWtf         | Logs current object as Wtf (What a Terrible Failure) log | `obj.logWtf()`       |



### Network

| Method                       | Description                              | Example                        |
| ---------------------------- | ---------------------------------------- | ------------------------------ |
| Context.isNetworkAvailable() | Checks for network availability. (Needs android.permission.ACCESS_NETWORK_STATE permission) | `if(isNetworkAvailable()) { }` |



### Null-Safety

| Method             | Description                    | Example          |
| ------------------ | ------------------------------ | ---------------- |
| Number?.orZero()   | Returns Zero (0) if it is null | `num.orZero()`   |
| Int?.orZero()      | Returns Zero (0) if it is null | `num.orZero()`   |
| Long?.orZero()     | Returns Zero (0) if it is null | `num.orZero()`   |
| Float?.orZero()    | Returns Zero (0) if it is null | `num.orZero()`   |
| Double?.orZero()   | Returns Zero (0) if it is null | `num.orZero()`   |
| Boolean?.orFalse() | Returns false if it is null    | `bool.orFalse()` |



### RecyclerView

| Method                                   | Description                              | Example                             |
| ---------------------------------------- | ---------------------------------------- | ----------------------------------- |
| RecyclerView.Adapter.setEmptyStateView(view) | Sets an empty state view for the Recycler view which automatically shown/hidden based on current state of the data | [Click Here](#recyclerview-example) |



### Spinner

| Method                                   | Description                              | Example                        |
| ---------------------------------------- | ---------------------------------------- | ------------------------------ |
| Spinner.onItemSelected { }               | Callback when spinner item is selected   | [Click Here](#spinner-example) |
| Spinner.setItems(items, layoutResId) { //item to string function } | Sets ArrayList of objects with an additional string conversion method for objects | [Click Here](#spinner-example) |



### String

| Method             | Description                              | Example                 |
| ------------------ | ---------------------------------------- | ----------------------- |
| String.isEmail()   | Checks if a string is a valid email      | `if(myStr.isEmail())`   |
| String.isNumeric() | Checks if String is Number. Checks against regex `^[0-9]+$` | `if(myStr.isNumeric())` |



### Toast

| Method                                | Description                              | Example                   |
| ------------------------------------- | ---------------------------------------- | ------------------------- |
| [Context/Fragment].toast(msg)         | Shows a toast message with current context | `toast("Hello World!")`   |
| [Context/Fragment].shortToast(msg)    | Shows a toast message with current context for short duration | `shortToast("Hello")`     |
| [Context/Fragment].longToast(msg)     | Shows a toast message with current context for long duration | `longToast("Hello")`      |
| [Context/Fragment].toastNow(msg)      | Cancels all current queued toast and show the toast now | `toastNow("Hello World")` |
| [Context/Fragment].shortToastNow(msg) | Cancels all current queued toast and show the toast now for short duration | `shortToastNow("Hello")`  |
| [Context/Fragment].longToastNow(msg)  | Cancels all current queued toast and show the toast now for long duration | `longToastNow("Hello")`   |



### View

| Method                                 | Description                              | Example                           |
| -------------------------------------- | ---------------------------------------- | --------------------------------- |
| View.hide()                            | Sets the view's visibility to GONE       | `progressBar.hide()`              |
| View.show()                            | Sets the view's visibility to VISIBLE    | `progressBar.show()`              |
| View.invisible()                       | Sets the view's visibility to INVISIBLE  | `progressBar.invisible()`         |
| View.toggleVisibility()                | Toggle's view's visibility. If View is visible, then sets to gone. Else sets Visible | `progressBar .toggleVisibility()` |
| hideViews(view1, view2, ...)           | Hides all the views passed in the arguments | `hideViews(v1,v2,v3)`             |
| showViews(view1, view2, ...)           | Shows all the views passed in the arguments | `showViews(v1,v2,v3)`             |
| View.onClick { }                       | Sets the onClick listener on the View    | [Click Here](#view-example)       |
| View.onLongClick { }                   | Sets the onLongClick listener on the View | [Click Here](#view-example)       |
| View.fadeIn(optionalDuration)          | Fades in the View                        | `myView.fadeIn(600)`              |
| View.fadeOut(optionalDuration)         | Fades out the View                       | `myView.fadeOut(500)`             |
| View.fadeTo(alpha, optionalDuration)   | Fades to a specific alpha between 0 to 1 | `myView.fadeTo(0.5f)`             |
| View.enterFromLeft(optionalDuration)   | Animation: Enter from left of the screen | `myView.enterFromLeft()`          |
| View.enterFromRight(optionalDuration)  | Animation: Enter from right              | `myView.enterFromRight()`         |
| View.enterFromTop(optionalDuration)    | Animation: Enter from top                | `myView.enterFromTop()`           |
| View.enterFromBottom(optionalDuration) | Animation: Enter from bottom             | `myView.enterFromBottom()`        |
| View.exitToLeft(optionalDuration)      | Animation: Exit to left of the screen    | `myView.exitToLeft()`             |
| View.exitToRight(optionalDuration)     | Animation: Exit to right                 | `myView.exitToRight()`            |
| View.exitToTop(optionalDuration)       | Animation: Exit to top                   | `myView.exitToTop()`              |
| View.exitToBottom(optionalDuration)    | Animation: Exit to bottom                | `myView.exitToBottom()`           |





## Examples



#### Collections Example

```kotlin
fun doSomething() {
    val myList = mutableListOf("a","b","c","d")

    // This will not add "a" as it is already there
    myList.addIfNew("a") 

    // Below will add "e" as it is not present in the list
    myList.addIfNew("e")
    
    // "e" will be added if not already present in the list else it will be deleted
    myList.toggle("e")

    // performs some operation if item is there
    myList.doIfContained("d") { 
      print("d is there") 
    } 

    // Below line does nothing as item is not present in the list
    myList.doIfContained("g") { 
      print("g is there") 
    } 
  
}
```

[↑ Back to Collections](#collections)

#### Data-binding Example

```kotlin
lateinit val mBinding = ActivityMainBinding

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

	// directly call setBindingView instead of DataBindingUtil.setContentView
    mBinding = setBindingView(R.layout.abc_action_bar_title_item)
        
}
```

[↑ Back to Data-Binding](#data-binding)



#### EditText Example

```kotlin
// directy get edit text value
Log.d(TAG, editText.value) 

// sets the text in the edit text
editText.value = "example@example.com"

// apply transforamtion methods
editText.setUppercaseTransformation()
editText.setLowercaseTransformation()

// text watcher (text changed listener)
// example 1 - when only onTextChanged needed
editText.addTextWatcher { s, start, count, after ->
  	Log.d("text changed!")
}

// example 2 - optinally pass afterTextChanged/beforeTextChanged
editText.addTextWatcher(
	afterTextChanged = { s -> },
    beforeTextChanged = { s, start, count, after ->  }
) { s, start, count, after ->
  		// this is on text changed
}
```

[↑ Back to EditText](#edittext)



#### Fragments Example

```kotlin
// transaction is begin and commited at the end for you!
fragmentManager.transact {
  	replace(R.id.container, MyFragment.newInstance())
}
```

[↑ Back to Fragments](#fragments)



#### RecyclerView Example

```kotlin
fun doSomething() {
  	// sets the empty state to recycler view's adpater
  	recyclerView.adapter.setEmptyStateView(noDataView)
}
```

[↑ Back to RecyclerView](#recyclerview)



#### Spinner Example

```kotlin
fun doSomething() {
	// Generates the adapter from the ArrayList of Object and
    // accepts layout file resource and Object to String conversion method.

	spinner.setItems(items) { it.name + " (" + it.code + ")" }  
  	// last lamda function converts item instance to string for spinner

	// onItemChanged - simpler callback method for OnItemSelectedListener 
	mBinding.spinner.onItemSelected { _, _, position, _ ->
		val (name, _) = countries[position.orZero()]
		toast("You selected : $name")
	}
}
```

[↑ Back to Spinner](#spinner)



#### View Example

```kotlin
fun doSomething() {
  
  // sets onclick listener with the view as the scope
  myView.onClick {
     alpha = 0.5f  // access the view properties directly
     print("alpha set to 0.5")
  }
  
  // sets onLongClick listener with view as the scope
  myView.onLongClick {
     alpha = 1f  // access the view properties directly
     print("alpha set to 1")
  }
}
```

[↑ Back to View](#view)