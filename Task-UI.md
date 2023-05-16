# Single Task
Function takes dataclass 'Event' and returns the action on check of checkbox  
Desplaying label of Task and possibility of checking the task
```Kotlin
fun Task(
    navController: NavController<Destinations>,
    event: Event,
    check:(event: Event) -> Unit
)
```

# Task List
Function take users only Tasks from db and display it as individual Single Task
```Kotlin
fun TaskList
```
Scrollable Tab Row allows user to select and add their category/taskList
```Kotlin
ScrollableTabRow(
    selectedTabIndex = i, edgePadding = 15.dp, modifier = Modifier.fillMaxWidth(), divider = {}
) {
    titles.forEachIndexed { index, title ->
        Tab(modifier = Modifier.weight(1f),
            selected = i == index,
            onClick = {
                category = title
                i = index
            },
                    unselectedContentColor = MaterialTheme.colorScheme.onBackground,
                    text = { Text(text = title.name, maxLines = 1) })
            }
        Tab(selected = selAdd,
            onClick = {
                selAdd = true
                addingGroup = true
            },
            unselectedContentColor = MaterialTheme.colorScheme.onBackground,
            text = {
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Text(text = "Add new ", maxLines = 1)
                    Icon(
                        Icons.Filled.Add,
                        contentDescription = "Add Icon",
                        tint = MaterialTheme.colorScheme.onBackground
                    )
            }})}
```
## LazyColumn
Column with all of user tasks in curent category
```Kotlin
LazyColumn(
    Modifier
        .fillMaxSize()
        .background(MaterialTheme.colorScheme.background)
) {
    items(todos) { ev ->
        Task(navController, ev){
            scope.launch {
                taskRepo.toggle(it)
            }}}}
```