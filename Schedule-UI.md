# Single Event
Function takes dataclass 'Event' and display label of it
```Kotlin
fun SingleEvent(
    navController: NavController<Destinations>, 
    event: Event, 
    dateNow: LocalDate? = null)
```

function check if it's single day event or multiple day event order to display time label
```Kotlin
if (event.timeStart!=null&&event.timeEnd!=null) {
    if (LocalDate.parse(event.dateStart,formatter)==LocalDate.parse(event.dateEnd,formatter)) {
        Text(text = "${event.timeStart.takeLast(5)} - ${event.timeEnd.takeLast(5)}")
    }else{
        if (LocalDate.parse(event.dateStart,formatter)==dateNow){
            Text(text = event.timeStart.takeLast(5))
        }else if (LocalDate.parse(event.dateEnd,formatter)==dateNow){
            Text(text = event.timeEnd.takeLast(5))
        }}}
```
# DateShow
Displaying date label
```Kotlin
fun DateShow(dateD: String)
```

# Schedule
Function takes all users events and tasks with date set
```Kotlin
fun Schedule
```

Displayin user Events and date label
```Kotlin
LazyColumn(modifier = Modifier.weight(1f)) {
    if (events.isNotEmpty()) {
        items(listDates(date, maxDate)) {
	    val e = events.filter { ev ->
	        ev.dateEnd != null && LocalDate.parse(
		    ev.dateEnd,
		    formatter
		) >= it && LocalDate.parse(ev.dateStart, formatter) <= it
	}
        if (e.isNotEmpty() || it == date)
            DateShow(dateD = it.toString())
	        e.forEach { ev ->
		    SingleEvent(navController = navController, event = ev, it)
	        }
	    }
	} else {
	    item { DateShow(LocalDate.now().format(formatter).toString()) }
	}
	item {
	    Spacer(modifier = Modifier.padding(30.dp))
	}
}
```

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

If Event has been passed then use it to edit otherwise create new Event
```Kotlin
var event by remember {
    mutableStateOf(
        ev?: Event(
            id = null,
            owner_id = null,
            name = "",
            description = "",
            category_id = 0,
            dateEnd = null,
            dateStart = null,
            timeEnd = null,
            timeStart = null,
            type = isTask,
            checked = false,
            color = "#2471a3",
            mainTask_id = null,
            subList = listOf()
        ) ) }
```

