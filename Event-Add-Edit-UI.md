# Color picker
Displaying grid with colors user can choose
returns action to close it and returning color as a string
```Kotlin
fun PickAColor(
    closeAdder: () -> Unit = {},
    returnString: (String) -> Unit)
```

# Event Add/Edit
Function can take data class 'Event' and must receive boolean to determine what type of adding will be showing
```Kotlin
fun EventAddEdit(
    navController: NavController<Destinations>, 
    ev: Event?, 
    isTask:Boolean)
```


