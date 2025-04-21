Okay, let's create a different Spec2 application: a **Simple Task Manager**.

This app will allow users to:
1.  Add tasks with descriptions.
2.  View a list of tasks.
3.  Mark tasks as complete/incomplete using a checkbox directly in the list.
4.  Filter tasks (All, Pending, Completed).
5.  Remove tasks.

**Step 1: Define the Data Model (Task)**

```smalltalk
Object << #Task
	slots: { #description . #isComplete };
	package: 'MyTaskManager'
```

Class-side convenience creator

```smalltalk
Task class >> description: aString
    ^ self new
        description: aString;
        yourself
```

Add accessor methods, initialization, and a helper method:

```smalltalk
"In class Task"

accessing
description
    ^ description

description: aString
    description := aString

isComplete
    ^ isComplete ifNil: [ false ] "Default to false if not set"

isComplete: aBoolean
    isComplete := aBoolean

actions
toggleComplete
    self isComplete: self isComplete not.

initialize
    super initialize.
    description := ''.
    isComplete := false.

printing
printOn: aStream
    super printOn: aStream.
    aStream
        nextPut: $(;
        nextPutAll: self description;
        nextPutAll: (self isComplete ifTrue: [' - Done'] ifFalse: [' - Pending']);
        nextPut: $)
```

**Step 2: The Repository (TaskRepository)**

Instance side:

```smalltalk
Object << #TaskRepository
	slots: { #tasks };
	package: 'MyTaskManager'
```

Class side:

```smalltalk
Object class << TaskRepository class
	slots: { #uniqueInstance }

TaskRepository class >> default
    "Return the singleton instance"
    ^ self uniqueInstance

TaskRepository class >> reset
    "Reset the singleton instance - useful for testing"
    uniqueInstance := nil

TaskRepository class >> uniqueInstance
    "Lazy initialization of the singleton instance"
    ^ uniqueInstance ifNil: [ uniqueInstance := self new ]

```
Instance side:

```smalltalk
TaskRepository >> addTask: aTask
    tasks add: aTask.
    ^ aTask


TaskRepository >> initialize
    super initialize.
    tasks := OrderedCollection new.
    self loadSampleData.

TaskRepository >> loadSampleData
    "Only load sample data if repository is empty"
    tasks ifNotEmpty: [ ^ self ].
    
    self addTask: (Task description: 'Learn Pharo').
    self addTask: (Task description: 'Build Spec2 App').
    (tasks at: 2) isComplete: true.
    self addTask: (Task description: 'Drink Coffee').

TaskRepository >> removeTask: aTask
    tasks remove: aTask ifAbsent: [ ].
    ^ aTask

TaskRepository >> tasks
	^ tasks
```


**Step 3: Create the Spec Application (`TaskManagerApp`)**

```smalltalk
SpPresenter << #TaskManagerApp
	slots: {
			 #displayedTasks .
			 #selectedTask .
			 #taskList .
			 #taskInputField .
			 #addButton .
			 #removeButton .
			 #filterAllRadio .
			 #filterPendingRadio .
			 #filterCompletedRadio .
			 #currentFilter };
	package: 'MyTaskManager'
```

Class side:

```smalltalk
 TaskManagerApp class >> open
    <example>
    | inst |
    inst := self new.
    inst open title: 'Simple Task Manager'. "Set a window title"
    ^ inst

```

Instance side:

```smalltalk
"In class TaskManagerApp"
TaskManagerApp >> addTask
    | description newTask |
    description := taskInputField text trimBoth.
    description ifEmpty: [ ^ self ]. "Do nothing if input is empty"
    
    newTask := Task description: description.
    self taskRepository addTask: newTask.
    
    taskInputField text: ''. "Clear input"
    taskInputField takeKeyboardFocus.
    
    self applyFilter. "Re-apply filter to show the new task"

TaskManagerApp >> applyFilter
    | previouslySelected allTasks |
    previouslySelected := selectedTask. "Remember selection"
    selectedTask := nil.
    removeButton disable.

    "Get tasks from repository"
    allTasks := self taskRepository tasks.
   
    displayedTasks removeAll.
    allTasks do: [ :task |
        	| shouldInclude all pending completed |
			all := (currentFilter == #all).
			pending := ( currentFilter == #pending and:  task isComplete not ).
			completed := ( currentFilter == #completed and:  task isComplete ).
		
       	shouldInclude := all
            or: [ pending 
            or: completed ].
            
       	shouldInclude ifTrue: [ 
            displayedTasks add: task ].
    ].
    
    taskList items: displayedTasks.
    
    "Try to restore selection if the item is still visible"
    (displayedTasks includes: previouslySelected) ifTrue: [
        taskList selectItem: previouslySelected.
    ].

TaskManagerApp >> connectPresenters
    "Connect List Selection"
    taskList whenSelectionChangedDo: [ :selection | 
        self onTaskSelection: selection ].
    
    "Connect Filter Changes"
    filterAllRadio  whenActivatedDo: [ 
		currentFilter := #all.
		self applyFilter ].
    filterPendingRadio  whenActivatedDo: [ 
		currentFilter := #pending.
		self applyFilter ].
    filterCompletedRadio whenActivatedDo: [ 
		currentFilter := #completed.
		self applyFilter ].
    
    "Connect Input Field Submission (Enter key)"
    taskInputField whenSubmitDo: [ :text | 
        self addTask ].

TaskManagerApp >> defaultLayout
    | filterLayout inputLayout buttonLayout |
    
    filterLayout := SpBoxLayout newHorizontal
        add: filterAllRadio;
        add: filterPendingRadio;
        add: filterCompletedRadio;
        spacing: 10;
        yourself.
    
    inputLayout := SpBoxLayout newHorizontal
        add: taskInputField expand: true fill: true padding: 0;
        add: addButton expand: false fill: false padding: 0;
        spacing: 5;
        yourself.
    
    buttonLayout := SpBoxLayout newHorizontal
        addLast: removeButton expand: false;
        yourself.
    
    ^ SpBoxLayout newVertical
        add: filterLayout height: self class toolbarHeight;
        add: taskList expand: true fill: true padding: 0;
        add: inputLayout height: self class inputTextHeight;
        add: buttonLayout height: self class buttonHeight;
        spacing: 5;
        yourself
```

*Self-Correction:* Using `SpCheckBoxTableColumn` is much better for the "Done" status than just displaying text. It allows direct interaction. The `onActivation:` block handles the click.

**Step 4: Implement Application Logic and State Management**

```smalltalk
"In class TaskManagerApp"

initializePresenter
    super initializePresenter.

    "Load sample data (optional)"
    self loadSampleData.
    self applyFilter. "Apply initial filter to populate displayedTasks and the list"

    "Connect List Selection"
    taskList whenSelectionChangedDo: [ :selection | self onTaskSelected: selection ].

    "Connect Filter Changes"
    filterGroup whenSelectedRadioButtonChangedDo: [ self filterChanged ].

    "Connect Input Field Submission (Enter key)"
    taskInputField whenSubmitDo: [ :presenter | self addTask ].


loadSampleData
    allTasks add: (Task description: 'Learn Pharo').
    allTasks add: (Task description: 'Build Spec2 App' isComplete: true).
    allTasks add: (Task description: 'Drink Coffee').


onTaskSelected: aSelectionPresenter
    selectedTask := aSelectionPresenter selectedItem.
    selectedTask ifNotNil: [
        removeButton enable.
    ] ifNil: [
        removeButton disable.
    ].

filterChanged
    | selectedRadio |
    selectedRadio := filterGroup selectedRadioButton.
    selectedRadio == filterAllRadio ifTrue: [ currentFilter := #all ].
    selectedRadio == filterPendingRadio ifTrue: [ currentFilter := #pending ].
    selectedRadio == filterCompletedRadio ifTrue: [ currentFilter := #completed ].

    self applyFilter.

applyFilter
    | previouslySelected |
    previouslySelected := selectedTask. "Remember selection"
    selectedTask := nil. "Reset selection before filtering"
    removeButton disable.

    displayedTasks removeAll.
    allTasks do: [ :task |
        | include |
        include := currentFilter == #all
            or: [ currentFilter == #pending and: task isComplete not ]
            or: [ currentFilter == #completed and: task isComplete ].
        include ifTrue: [ displayedTasks add: task ].
    ].
    taskList items: displayedTasks.

    "Try to restore selection if the item is still visible"
    (displayedTasks includes: previouslySelected) ifTrue: [
        taskList selectItem: previouslySelected.
        "Selection change handler will re-enable button if needed"
    ].


addTask
    | desc newTask |
    desc := taskInputField text trimBoth.
    desc ifEmpty: [ ^ self ]. "Do nothing if input is empty"

    newTask := Task description: desc.
    allTasks add: newTask.

    taskInputField text: ''. "Clear input"
    taskInputField requestFocus.

    self applyFilter. "Re-apply filter to show the new task if it matches"


toggleTaskStatus: aTask
    "This is called directly by the checkbox column's activation block"
    aTask ifNil: [ ^ self ].
    aTask toggleComplete.

    "Refresh the list to show the change AND potentially re-filter"
    self applyFilter.
    "Note: applyFilter handles updating the list view"
    "Alternative (if filter doesn't change): taskList refreshItem: aTask."


removeSelectedTask
    selectedTask ifNil: [ ^ self ].

    (self confirm: 'Remove task "' , selectedTask description , '"?') ifFalse: [ ^ self ].

    allTasks remove: selectedTask ifAbsent: [].
    "selectedTask is now invalid"
    selectedTask := nil.
    removeButton disable.

    self applyFilter. "Update the list"
```

*Self-Correction:* The `toggleTaskStatus:` method needs to call `applyFilter` because changing a task's status might make it appear or disappear depending on the current filter. Simply refreshing the item (`refreshItem:`) isn't sufficient if the filter criteria change its visibility. Also, added logic to try and restore selection after filtering.

**Step 5: Add Class-Side Method to Open the App**

```smalltalk
"In class TaskManagerApp class"

defaultSpec
    <spec>
    ^ super defaultSpec

open
    <example>
    | inst |
    inst := self new.
    inst openWithSpec title: 'Simple Task Manager'. "Set a window title"
    ^ inst
```

**Step 6: How to Run**

1.  **Create the Package:** Open the System Browser. Right-click in the package list and choose "Add package...". Name it `MyTaskManager`.
2.  **Create the `Task` Class:** Select the `MyTaskManager` package. Paste the code for the `Task` class (definition, accessors, `toggleComplete`, `initialize`, `printOn:`, class-side creator). Right-click and "Accept" (Ctrl+S).
3.  **Create the `TaskManagerApp` Class:** Select the `MyTaskManager` package again. Paste the code for the `TaskManagerApp` class definition. Accept (Ctrl+S).
4.  **Add Methods to `TaskManagerApp`:** Paste the code for `initializeWidgets`, `defaultLayout`, `initializePresenter`, `loadSampleData`, `onTaskSelected:`, `filterChanged`, `applyFilter`, `addTask`, `toggleTaskStatus:`, and `removeSelectedTask` into the code pane while `TaskManagerApp` is selected. Accept (Ctrl+S) each one or accept all at once.
5.  **Add Class-Side Methods:** Select `TaskManagerApp class` (toggle the "Class" button). Paste the code for `defaultSpec` and `open`. Accept (Ctrl+S).
6.  **Run:** Open a Playground (Ctrl+O Ctrl+W). Type `TaskManagerApp open` and "Do it" (Ctrl+D).

You should now have a working Task Manager application!