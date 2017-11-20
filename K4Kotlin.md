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

