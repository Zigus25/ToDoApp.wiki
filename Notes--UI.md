# Single Note
Function takes dataclass 'Note' and display the label of it
```Kotlin
fun SingleNote(
    note: Note,
    navController: NavController<Destinations>
)
```

# Note list
Function take users notes from db and display it as individual Single Note
```Kotlin
fun NoteList
```
## LazyVertical grid
It takes and desplay notes in ther individual dimensions
```Kotlin
LazyVerticalStaggeredGrid(
    modifier = Modifier
        .fillMaxSize()
        .background(MaterialTheme.colorScheme.background),
    columns = StaggeredGridCells.Adaptive(150.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(notes) { note ->
        SingleNote(note, navController)
    }
}
```

# Note add/edit
Adding and editing user note.
```Kotlin
fun NoteAdding(
    navController: NavController<Destinations>,
    noteP: Note?
)
```
## Usage
After clicked 
* Single Note
* Button of adding in NoteList
If Note is passed then it can be edit else crate new note
```Kotlin 
var note by remember {
    mutableStateOf(
        noteP?: Note(
            "",
            null,
            "",
            null
        ))
}
```
2 outlinedTextField's one for name one for description
```Kotlin
OutlinedTextField()
```
