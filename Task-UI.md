# Single Task
Function takes dataclass 'Event' and returns the action on check of checkbox
```Kotlin
fun Task(
    navController: NavController<Destinations>,
    event: Event,
    check:(event: Event) -> Unit
)
```

# Task List
```Kotlin
fun TaskList
```
## On the top it's Scrollable Tab Row with category/task list name and with button to create new category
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
                }})
        }
```
## Then it's Column with all of the task in curent category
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
                        }
                    }
                }
            }
```