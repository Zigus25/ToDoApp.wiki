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

