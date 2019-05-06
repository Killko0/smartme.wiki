


## Reading JSON and using the data in the app
Since it is hard to demonstrate software engineering skills using all of the project I chose this part: Reading JSON from a file shipped with the app and using it in the app.

### Getting the raw data
To get the data from the JSON file I created a [class](https://github.com/Killko0/smartme/blob/master/app/src/main/java/berlin/code/smartme/smartme/data/HabitsData.kt) that holds a single function that returns a JSONArray object. It takes the reference to the file as an input, that way one can use any JSON file. In the unlikely case of the JSON file not existing or any other issue the function logs the exception and simply returns the empty JSONArray.
### Using the data
Then, one can simply create an instance of this class and call the method with the right parameters to get the json object:
```kotlin
val habitsData= HabitsData()
val habits = habitsData.readJson(context.assets.open("habits.json"))
```


