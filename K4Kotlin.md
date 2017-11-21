K4Kotlin's core module includes many extension functions which helps reduce boilerplate code and increases readability and productivity.



> This documentation is in progress



Functions are listed below:

### Collections

| Method                      | Description                              | Example |
| --------------------------- | ---------------------------------------- | ------- |
| addIfNew(element)           | Adds an element to the list if it does not currently present in the list |         |
| doIfContained(element) {  } | Performs some action on element if element is present in the list |         |



### Color

| Method                           | Description                              | Example |
| -------------------------------- | ---------------------------------------- | ------- |
| Context.getColorCompat(colorRes) | Get color from ContextCompat.getColor(context,color) |         |



### Conversations

| Method             | Description       | Example |
| ------------------ | ----------------- | ------- |
| Context.pxToDp(px) | Converts px to dp |         |
| Context.dpToPx(dp) | Converts dp to px |         |



### Data-Binding

| Method                               | Description                              | Example |
| ------------------------------------ | ---------------------------------------- | ------- |
| Activity.setBindingView(layoutResId) | Sets the activity content by calling DataBindingUtil.setContentView |         |



### Drawable

| Method                                   | Description                              | Example |
| ---------------------------------------- | ---------------------------------------- | ------- |
| Context.getDrawableCompat(drawableResId) | Get color from ContextCompat.getColor(context,color) |         |
| Drawable.setTintCompat(color)            | sets tint of the drawable using DrawableCompat.setTint |         |



### EditText

| Method                                   | Description                              | Example |
| ---------------------------------------- | ---------------------------------------- | ------- |
| EditText.value `property`                | Gets string with getText().toString() and sets string with setText() |         |
| EditText.setUppercaseTransformation()    | Sets Transformation to uppercase. Converts all lowercase letters typed to uppercase |         |
| EditText.setLowercaseTransformation()    | Sets Transformation to lowercase. Converts all uppercase letters typed to lowercase |         |
| EditText.addTextWatcher(afterTextChanged, beforeTextChanged, onTextChanged) | Accepts 3 text watcher methods with default empty implementation. Returns the TextWatcher added to EditText |         |



### Fragments

| Method                       | Description                              | Example |
| ---------------------------- | ---------------------------------------- | ------- |
| FragmentManager.transact { } | Runs a FragmentTransaction, then calls commit() for you. Just provide the logic in between. |         |



### Keyboard

| Method                  | Description             | Example |
| ----------------------- | ----------------------- | ------- |
| Activity.hideKeyboard() | Hides the soft keyboard |         |



### Log

| Method             | Description                              | Example |
| ------------------ | ---------------------------------------- | ------- |
| Any.TAG `property` | Get the name of the current class. Useful while printing logs with `Log.d(TAG, "")` as it will automatically get the current class's name. |         |
| Any.logD           | Logs current object as Debug log         |         |
| Any.logI           | Logs current object as Info log          |         |
| Any.logV           | Logs current object as Verbose log       |         |
| Any.logW           | Logs current object as Warning log       |         |
| Any.logE           | Logs current object as Error log         |         |
| Any.logWtf         | Logs current object as Wtf (What a Terrible Failure) log |         |



### Network

| Method                       | Description                              | Example |
| ---------------------------- | ---------------------------------------- | ------- |
| Context.isNetworkAvailable() | Checks for network availability. (Needs android.permission.ACCESS_NETWORK_STATE permission) |         |



### Null-Safety

| Method             | Description                    | Example |
| ------------------ | ------------------------------ | ------- |
| Number?.orZero()   | Returns Zero (0) if it is null |         |
| Int?.orZero()      | Returns Zero (0) if it is null |         |
| Long?.orZero()     | Returns Zero (0) if it is null |         |
| Float?.orZero()    | Returns Zero (0) if it is null |         |
| Double?.orZero()   | Returns Zero (0) if it is null |         |
| Boolean?.orFalse() | Returns false if it is null    |         |



### RecyclerView

| Method                                   | Description                              | Example |
| ---------------------------------------- | ---------------------------------------- | ------- |
| RecyclerView.Adapter.setEmptyStateView(view) | Sets an empty state view for the Recycler view which automatically shown/hidden based on current state of the data |         |



### Spinner

| Method                                   | Description                              | Example |
| ---------------------------------------- | ---------------------------------------- | ------- |
| Spinner.onItemSelected { }               | Callback when spinner item is selected   |         |
| Spinner.setItems(items, layoutResId) { //item to string function } | Sets ArrayList of objects with an additional string conversion method for objects |         |



### String

| Method             | Description                              | Example |
| ------------------ | ---------------------------------------- | ------- |
| String.isEmail()   | Checks if a string is a valid email      |         |
| String.isNumeric() | Checks if String is Number. Checks against regex `^[0-9]+$` |         |



### View

| Method                                 | Description                              | Example |
| -------------------------------------- | ---------------------------------------- | ------- |
| View.hide()                            | Sets the view's visibility to GONE       |         |
| View.show()                            | Sets the view's visibility to VISIBLE    |         |
| View.invisible()                       | Sets the view's visibility to INVISIBLE  |         |
| View.toggleVisibility()                | Toggle's view's visibility. If View is visible, then sets to gone. Else sets Visible |         |
| hideViews(view1, view2, ...)           | Hides all the views passed in the arguments |         |
| showViews(view1, view2, ...)           | Shows all the views passed in the arguments |         |
| View.onClick { }                       | Sets the onClick listener on the View    |         |
| View.onLongClick { }                   | Sets the onLongClick listener on the View |         |
| View.fadeIn(optionalDuration)          | Fades in the View                        |         |
| View.fadeOut(optionalDuration)         | Fades out the View                       |         |
| View.fadeTo(alpha, optionalDuration)   | Fades to a specific alpha between 0 to 1 |         |
| View.enterFromLeft(optionalDuration)   | Animation: Enter from left of the screen |         |
| View.enterFromRight(optionalDuration)  | Animation: Enter from right              |         |
| View.enterFromTop(optionalDuration)    | Animation: Enter from top                |         |
| View.enterFromBottom(optionalDuration) | Animation: Enter from bottom             |         |
| View.exitToLeft(optionalDuration)      | Animation: Exit to left of the screen    |         |
| View.exitToRight(optionalDuration)     | Animation: Exit to right                 |         |
| View.exitToTop(optionalDuration)       | Animation: Exit to top                   |         |
| View.exitToBottom(optionalDuration)    | Animation: Exit to bottom                |         |

