# Task Interface
## Add Category
Takes name of taskList/Category and add it to the DB
```Kotlin
suspend fun addCategory(name:String)
```
```Kotlin
override suspend fun addCategory(name: String) {
    api.postCategory(LoginData.token,name)
}
```
```Kotlin
override suspend fun addCategory(name: String) {
    database.calendarQueries.insertCategory(name)
}
```

## Get Category
Get all categories of user
```Kotlin
suspend fun getCategory():List<Category>
```
```Kotlin
override suspend fun getCategory(): List<Category> {
    return api.getCategories(LoginData.token)
}
```
```Kotlin
override suspend fun getCategory(): List<Category> {
    val list = mutableListOf<Category>()
    database.calendarQueries.selectCategorys().executeAsList().forEach{
        list.add(Category(it.id.toInt(),it.name,-1,null))
    }
    return list.toList()
}
```
## Delete Category
Deleting choosen category by id
```Kotlin
suspend fun delCategory(id:Int)
```
```Kotlin
override suspend fun delCategory(id: Int) {
    api.deleteCategory(LoginData.token,id)
}
```
```Kotlin
override suspend fun delCategory(id: Int) {
    database.calendarQueries.deleteCategory(id.toLong(),id.toLong())
}
```
## Get Tasks
Get all of Tasks in current category 
```Kotlin
suspend fun getTusks(id: Int): List<Event>
```
```Kotlin
override suspend fun getTusks(id: Int): List<Event> {
    return api.getTasksByCat(LoginData.token,id)
}
```
```Kotlin
fun consolidate(events:List<Event>): List<Event> {
    val list = events.toMutableList()
    for (i in (list.size -1) downTo 0) {
        val e = list[i]
        if (e.mainTask_id != null) {
            val j = list.indexOfFirst { it.id == e.mainTask_id }
            list[j] = list[j].copy(subList = list[j].subList + e)
        }
    }
    return list.filter { it.mainTask_id == null }
}

override suspend fun getTusks(id: Int): List<Event> {
    val list = mutableListOf<Event>()
    database.calendarQueries.selecFromtList(id.toLong()).executeAsList().forEach {
        list.add(Event(
            id = it.id.toInt(),
            owner_id = -1,
            name = it.Name,
            description = it.Description,
            category_id = it.Category.toInt(),
            timeStart = it.TimeStart,
            timeEnd = it.TimeEnd,
            dateStart = it.DateStart,
            dateEnd = it.DateEnd,
            type = it.Type,
            checked = it.Checked,
            color = it.Color,
            mainTask_id = it.MainTaskID?.toInt(),
            subList = listOf()
       ))
    }
    return consolidate(list.toList())
}
```

## Toggle Task
Toggle Task and all of it's sub tasks and parent Tasks
```Kotlin
suspend fun toggle(event: Event)
```
```Kotlin
override suspend fun toggle(event: Event) {
    api.toggleTask(LoginData.token,event)
}
```
```Kotlin
override suspend fun toggle(event: Event) {
    database.calendarQueries.toggleState(event.id!!.toLong())
    if (event.subList.isNotEmpty()){
        toggleCheckSub(event)
    }
    toggleCheckBack(event)
}

private fun toggleCheckBack(ev: Event){
    if (ev.mainTask_id!=null) {
        database.calendarQueries.changeStateFalse(ev.mainTask_id.toLong())
        val c = database.calendarQueries.selById(ev.mainTask_id.toLong()).executeAsOne()
        if (c.MainTaskID!=null){
            toggleCheckBack(
                Event(
                    id= c.id.toInt(),
                    owner_id = -1,
                    name = c.Name,
                    description = c.Description,
                    category_id = c.Category.toInt(),
                    timeStart = c.TimeStart,
                    timeEnd = c.TimeEnd,
                    dateStart = c.DateStart,
                    dateEnd = c.DateEnd,
                    type = c.Type,
                    checked = c.Checked,
                    color = c.Color,
                    mainTask_id = c.MainTaskID.toInt(),
                    subList = listOf()))
        }
    }
}
private fun toggleCheckSub(ev: Event){
    database.calendarQueries.changeStateTrueWhere(ev.id!!.toLong())
    if (ev.subList.isNotEmpty()){
        ev.subList.forEach{
            toggleCheckSub(it)
        }
    }
}
```
# Notes Interface
## Get Notes
```Kotlin
suspend fun getNotes(): List<Note>
```
```Kotlin
override suspend fun getNotes(): List<Note> {
    return api.getNotes(LoginData.token)
}
```
```Kotlin
override suspend fun getNotes(): List<Note> {
    val list = mutableListOf<Note>()
    database.noteQueries.selectNotes().executeAsList().forEach {
        list.add(
            Note(
                id = it.id.toInt(),
                name = it.name,
                description = it.description,
                owner_id = -1
            )
        )
    }
    return list.toList()
}
```
## Add Note
```Kotlin
suspend fun addNote(note: Note)
```
```Kotlin
override suspend fun addNote(note: Note) {
    api.newNote(LoginData.token,note)
}
```
```Kotlin
override suspend fun addNote(note: Note) {
    note.description?.let { database.noteQueries.insert(note.name,-1, it) }
}
```
## Delete Note
```Kotlin
suspend fun deleteNote(id:Int)
```
```Kotlin
override suspend fun deleteNote(id: Int) {
    api.delNote(LoginData.token,id)
}
```
```Kotlin
override suspend fun deleteNote(id: Int) {
    database.noteQueries.deleteNote(id.toLong())
}
```
## Update Note
```Kotlin
suspend fun updateNote(note: Note)
```
```Kotlin
override suspend fun updateNote(note: Note) {
    api.newNote(LoginData.token,note)
}
```
```Kotlin
override suspend fun updateNote(note: Note) {
    note.id?.let { note.description?.let { it1 ->
        database.noteQueries.updateNote(note.name,
            it1, it.toLong())
    } }
}
```
# Clendar Interface
## Add Event
```Kotlin
suspend fun addEvent(ev:Event,subList: List<String>)
```
```Kotlin
override suspend fun addEvent(ev: Event, subList: List<String>) {
    api.newEvent(LoginData.token,createEVS(ev, subList))
}
private fun createEVS(ev: Event,subList: List<String>):evS{
    return evS(
        id = ev.id,
        owner_id = ev.owner_id,
        name = ev.name,
        description = ev.description,
        category_id = ev.category_id,
        timeStart = ev.timeStart,
        timeEnd = ev.timeEnd,
        dateStart = ev.dateStart,
        dateEnd = ev.dateEnd,
        type = ev.type,
        checked = ev.checked,
        color = ev.color,
        mainTask_id = ev.mainTask_id,
        subList = subList
    )
}
```
```Kotlin
override suspend fun addEvent(ev: Event, subList: List<String>) {
    database.calendarQueries.addEvent(
        null,
        ev.name,
        ev.description,
        ev.category_id.toLong(),
        ev.timeStart,
        ev.timeEnd,
        ev.dateStart,
        ev.dateEnd,
        ev.type,
        ev.checked,
        ev.color,
        ev.mainTask_id?.toLong()
    )
    val id = database.calendarQueries.selMyID().executeAsOne().max
    subList.forEach{
        database.calendarQueries.addEvent(null,it,"",ev.category_id.toLong(),null,null,null,null, Type = true, Checked = false, ev.color,id)
    }
}
```
## Update Event
```Kotlin
suspend fun updateEvent(ev: Event,subList:List<String>)
```
```Kotlin
override suspend fun updateEvent(ev: Event, subList: List<String>) {
    api.newEvent(LoginData.token,createEVS(ev, subList))
}
```
```Kotlin
override suspend fun updateEvent(ev: Event, subList: List<String>) {
    ev.id?.let {
        database.calendarQueries.updateEvent(
            ev.name,
            ev.description,
            ev.category_id.toLong(),
            ev.timeStart,
            ev.timeEnd,
            ev.dateStart,
            ev.dateEnd,
            ev.type,
            ev.checked,
            ev.color,
            ev.mainTask_id?.toLong(),
            it.toLong())
    }
    val size: Int? = ev.id?.let { namesSubList(it).size }
    if (size!=null){
        for (index in size until subList.size) {
            database.calendarQueries.addEvent(
                owner = null,
                Name = subList[index],
                Description = "",
                Category = ev.category_id.toLong(),
                TimeStart = null,
                TimeEnd = null,
                DateStart = null,
                DateEnd = null,
                Type = true,
                Checked = false,
                Color = ev.color,
                MainTaskID = ev.id.toLong()
            )
        }
    }
    ev.id?.let { database.calendarQueries.changeStateFalse(it.toLong()) }
    checkBack(ev.mainTask_id?.toLong())
}
```
## Delete Event
```Kotlin
suspend fun delEvent(ev: Event)
```
```Kotlin
override suspend fun delEvent(ev: Event) {
    api.deleteEvent(LoginData.token,ev)
}
```
```Kotlin
override suspend fun delEvent(ev: Event) {
    ev.id?.let { database.calendarQueries.deleteEvent(it.toLong(),it.toLong()) }
    if (ev.subList.isNotEmpty()){
        ev.subList.forEach {
            delEvent(it)
        }
    }
}
```
## Select by Date
```Kotlin
suspend fun selByDate(date: LocalDate):List<Event>
```
```Kotlin
override suspend fun selByDate(date: LocalDate): List<Event> {
    return api.getByDate(LoginData.token,date.toString())
}
```
```Kotlin
override suspend fun selByDate(date: LocalDate): List<Event> {
    val list = mutableListOf<Event>()
    database.calendarQueries.selBetweenDate(date.toString(),date.toString()).executeAsList().forEach {
        list.add(Event(
            id = it.id.toInt(),
            owner_id = -1,
            name = it.Name,
            description = it.Description,
            category_id = it.Category.toInt(),
            timeStart = it.TimeStart,
            timeEnd = it.TimeEnd,
            dateStart = it.DateStart,
            dateEnd = it.DateEnd,
            type = it.Type,
            checked = it.Checked,
            color = it.Color,
            mainTask_id = it.MainTaskID?.toInt(),
            subList = listOf()
        ))
    }
    return tR.consolidate(list.toList())
}
```