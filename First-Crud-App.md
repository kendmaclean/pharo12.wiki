DRAFT April 14, 2024

Note: Pharo is continuously evolving - therefore make sure you use a Pharo 12 image with this example.



Okay, let's create a simple CRUD (Create, Read, Update, Delete) application example using Pharo 12 and the Spec2 UI framework.

We'll create an application to manage a list of simple "Person" objects, each having a `name` and an `age`.

**1. The Domain Model (`Person`)**

First, define the object we want to manage.

```smalltalk
SpPresenter << #Person
    slots: { #name . #age };
    classVariableNames: ''
    package: 'SpecCRUD-Example-Model'
```

Add accessors and a basic initializer:

```smalltalk
Person >> initialize
    super initialize.
    name := ''.
    age := 0

Person >> name
    ^ name

Person >> name: aString
    name := aString

Person >> age
    ^ age

Person >> age: anInteger
    age := anInteger

Person >> displayString
    "Used for displaying in lists"
    ^ name, ' (', age asString, ')'

Person >> printOn: aStream
    "Standard printing"
    super printOn: aStream.
    aStream nextPut: $(.
    self displayString printOn: aStream.
    aStream nextPut: $)
```

**2. The Repository (`PersonRepository`)**

We need a place to store our `Person` objects. For simplicity, we'll use an in-memory repository implemented as a Singleton.

Instance side:
```smalltalk
Object << #PersonRepository
    slots: { #persons };
    package: 'SpecCRUD-Example-Model'
```

Class side:
```smalltalk
Object class << PersonRepository class
	slots: { #SoleInstance }
```

Implement the Singleton pattern and CRUD methods:

Class side:

```smalltalk
PersonRepository class >> initialize
    "Initialize the singleton instance"
    SoleInstance := nil

PersonRepository class >> current
    "Answer the singleton instance, creating it if necessary"
    ^ SoleInstance ifNil: [ SoleInstance := self new ]

PersonRepository class >> reset
    "Reset the repository (useful for testing)"
    SoleInstance := nil
```

Instance side:

```smalltalk
PersonRepository >> initialize
    "Initialize the instance with an empty collection"
    super initialize.
    persons := OrderedCollection new

PersonRepository >> allPersons
    "Answer all persons, sorted by name"
    ^ persons sorted: [ :a :b | a name < b name ]

PersonRepository >> addPerson: aPerson
    "Add a new person"
    persons add: aPerson

PersonRepository >> removePerson: aPerson
    "Remove a person"
    persons remove: aPerson ifAbsent: []

PersonRepository >> updatePerson: oldPerson with: newPersonData
    "Find oldPerson and update its state with data from newPersonData.
     Note: This assumes newPersonData is a Person object holding the new values.
     A more robust approach might involve finding by a unique ID if names/ages can change."
    | personToUpdate |
    personToUpdate := persons detect: [ :p | p == oldPerson ] ifNone: [ ^ self ]. "Find the exact instance"
    personToUpdate name: newPersonData name.
    personToUpdate age: newPersonData age.
```

**3. The Editor Dialog (`PersonEditor`)**

This dialog will be used for both creating and editing `Person` objects.

```smalltalk
SpDialogPresenter << #PersonEditor
    slots: { #person . #nameInput . #ageInput . #okButton . #cancelButton . #title };
    package: 'SpecCRUD-Example-UI'
```

Implement the UI layout and logic:

Class side:
```smalltalk
PersonEditor class >> openModalFor: aPerson title: aString
    "Open the editor modally.
     If aPerson is nil, we are creating a new Person.
     Otherwise, we are editing aPerson.
     Returns the edited/created person if OK is pressed, nil otherwise."
    | instance result |
    instance := self new.
    instance title: aString.
    instance person: (aPerson ifNil: [ Person new ] ifNotNil: [ aPerson copy ]). "Edit a copy"

    result := instance openModal. "Blocks until closed"

    ^ result ifNotNil: [ instance person ] ifNil: [ nil ]  "Return the person only if accepted"
```

Instance side:
```smalltalk
PersonEditor >> defaultLayout
    "Define the layout: labels and inputs vertically, buttons horizontally at the bottom"
    ^ SpBoxLayout newVertical
          add: 'Name:' expand: false;
          add: nameInput;
          add: 'Age:' expand: false;
          add: ageInput;
          add: (SpBoxLayout newHorizontal add: okButton; add: cancelButton; yourself) expand: false;
          yourself

PersonEditor >> initializePresenters
    "Create the UI components"
    nameInput := self newTextInput.
    ageInput := self newNumberInput
                    minimum: 0; "Optional: Set minimum age"
                    maximum: 150; "Optional: Set maximum age"
                    step: 1; "Optional: Spinner step"
                    yourself.

    okButton := self newButton
                    label: 'OK';
                    icon: (self iconNamed: #smallOk);
                    action: [ self ok ].

    cancelButton := self newButton
                        label: 'Cancel';
                        icon: (self iconNamed: #smallCancel);
                        action: [ self cancel ].

    self focusOrder
        add: nameInput;
        add: ageInput;
        add: okButton

PersonEditor >> initializeWindow: aWindowPresenter
    "Configure the dialog window"
    super initializeWindow: aWindowPresenter.
    aWindowPresenter
        title: self title;
        initialExtent: 300 @ 180

PersonEditor >> person
    "Answer the person being edited/created"
    ^ person

PersonEditor >> person: aPerson
    "Set the person and update the input fields"
    person := aPerson.
    nameInput text: person name.
    ageInput number: person age

PersonEditor >> ok
    "Called when OK button is pressed. Validate and apply changes."
    | name age |
    name := nameInput text trimBoth.
    age := ageInput number.

    (name isEmpty) ifTrue: [
        ^ UIManager default inform: 'Name cannot be empty.'.
    ].
    (age isNil or: [ age < 0 ]) ifTrue: [
         ^ UIManager default inform: 'Please enter a valid non-negative age.'.
    ].

    "Update the person object"
    person name: name.
    person age: age.

    "Close the dialog successfully"
    self accept

PersonEditor >> cancel
    "Called when Cancel button is pressed"
    super cancel
```

**4. The Main Browser (`PersonBrowser`)**

This is the main window showing the list and CRUD buttons.

```smalltalk
SpPresenter << #PersonBrowser
    slots: { #listPresenter . #addButton . #editButton . #deleteButton . #selectedPerson };
    package: 'SpecCRUD-Example-UI'
```

Implement the main UI:

Class side:
```smalltalk
PersonBrowser class >> open
    "Convenience method to open the browser"
    <script>
    ^ self new open
```

Instance side:
```smalltalk
PersonBrowser >> defaultLayout
    "List on top, buttons below"
    ^ SpBoxLayout newVertical
          add: listPresenter;
          add: (SpBoxLayout newHorizontal
                   add: addButton expand: false;
                   add: editButton expand: false;
                   add: deleteButton expand: false;
                   yourself)
              expand: false;
          yourself

PersonBrowser >> initializePresenters
    "Create and configure the UI components"
    listPresenter := self newList.
    listPresenter displayBlock: [ :item | item displayString ]. "How to show persons in the list"
    listPresenter whenSelectionChangedDo: [ :selection | self updateSelection: selection ].

    addButton := self newButton
                     label: 'Add';
                     icon: (self iconNamed: #smallAdd);
                     action: [ self addPerson ].

    editButton := self newButton
                      label: 'Edit';
                      icon: (self iconNamed: #smallEdit);
                      action: [ self editPerson ];
                      disable. "Initially disabled"

    deleteButton := self newButton
                        label: 'Delete';
                        icon: (self iconNamed: #smallDelete);
                        action: [ self deletePerson ];
                        disable. "Initially disabled"

    self updatePersonList "Load initial data"

PersonBrowser >> initializeWindow: aWindowPresenter
    "Configure the main window"
    aWindowPresenter
        title: 'Person CRUD Example';
        initialExtent: 400 @ 300

PersonBrowser >> updatePersonList
    "Refresh the list from the repository and maintain selection if possible"
    | previouslySelected |
    previouslySelected := selectedPerson.
    listPresenter items: PersonRepository current allPersons.

    "Try to re-select the previously selected item"
    (previouslySelected notNil and: [ listPresenter items includes: previouslySelected ])
        ifTrue: [ listPresenter selectItem: previouslySelected ]
        ifFalse: [ self updateSelection: listPresenter selection ] "Update button states even if selection cleared"

PersonBrowser >> updateSelection: aSelectionPresenter
    "Called when the list selection changes"
    selectedPerson := aSelectionPresenter selectedItem.
    editButton enabled: selectedPerson notNil.
    deleteButton enabled: selectedPerson notNil

PersonBrowser >> addPerson
    "Open the editor to add a new person"
    | newPerson |
    newPerson := PersonEditor openModalFor: nil title: 'Add New Person'.
    newPerson ifNotNil: [
        PersonRepository current addPerson: newPerson.
        self updatePersonList.
        listPresenter selectItem: newPerson "Select the newly added item"
    ]

PersonBrowser >> editPerson
    "Open the editor to edit the selected person"
    | editedPerson originalPerson |
    selectedPerson ifNil: [ ^ self ]. "Should not happen if button is enabled, but be safe"

    originalPerson := selectedPerson. "Keep track of the original instance"
    editedPerson := PersonEditor openModalFor: originalPerson title: 'Edit Person'.

    editedPerson ifNotNil: [
        "Update the original person object in the repository with the new data"
        PersonRepository current updatePerson: originalPerson with: editedPerson.
        self updatePersonList. "Refresh the list"
        listPresenter selectItem: originalPerson "Re-select the edited item (it's the same instance)"
    ]


PersonBrowser >> deletePerson
    "Delete the selected person after confirmation"
    | personToDelete |
    personToDelete := selectedPerson.
    personToDelete ifNil: [ ^ self ]. "Should not happen"

    (SpUIManager default confirm: 'Are you sure you want to delete ', personToDelete displayString, '?' title: 'Confirm Deletion')
        ifTrue: [
            PersonRepository current removePerson: personToDelete.
            selectedPerson := nil. "Clear selection reference"
            self updatePersonList "Refresh the list"
        ]
        ifFalse: [ ^ nil ]
```

**How to Use:**

1.  **Load the Code:** Create the packages `SpecCRUD-Example-Model` and `SpecCRUD-Example-UI`. Copy and paste the code for `Person`, `PersonRepository`, `PersonEditor`, and `PersonBrowser` into their respective packages. Execute (Do it) the code for each class definition and its methods. Don't forget `PersonRepository initialize.` and `PersonRepository class >> initialize`.
2.  **Run the Application:** Execute the following code in a Playground:
    ```smalltalk
    PersonBrowser open
    ```
    *Or, select the expression `PersonBrowser open` and press `Cmd+Shift+O` (macOS) or `Ctrl+Shift+O` (Windows/Linux) for the "Open" command.*

**Explanation:**

1.  **Model (`Person`):** A plain Smalltalk object holding data. `displayString` helps show it nicely in the UI.
2.  **Repository (`PersonRepository`):** Manages the collection of `Person` objects. It's a Singleton (`current` class method) and provides basic `add`, `remove`, `update`, and `all` operations. We store data in an `OrderedCollection`.
3.  **Editor (`PersonEditor`):** A `SpDialogPresenter` subclass.
    *   It takes a `Person` object (or `nil` for new) via the class-side `openModalFor:title:` method. *Crucially, it edits a **copy*** to avoid modifying the original object if the user cancels.
    *   `initializePresenters` sets up the input fields (`SpTextInputFieldPresenter`, `SpNumberInputPresenter`) and buttons.
    *   `defaultLayout` arranges these presenters.
    *   `person:` populates the UI fields from the person object.
    *   `ok` validates input, updates the *copied* `person` instance, and calls `accept` (which makes `openModal` return `true`).
    *   `cancel` calls `reject` (making `openModal` return `false`).
    *   The class-side method returns the *edited copy* if OK was pressed, otherwise `nil`.
4.  **Browser (`PersonBrowser`):** The main `SpPresenter`.
    *   `initializePresenters` creates the list (`SpListPresenter`) and buttons (`SpButtonPresenter`).
    *   `defaultLayout` arranges them.
    *   `updatePersonList` fetches data from the `PersonRepository` and updates the `listPresenter.items`.
    *   `whenSelectionChangedDo:` connects list selection changes to the `updateSelection:` method, which enables/disables Edit/Delete buttons and stores the `selectedPerson`.
    *   `addPerson`, `editPerson`, `deletePerson` methods handle the button actions:
        *   They interact with the `PersonRepository`.
        *   They use `PersonEditor openModalFor:title:` to get user input for Add/Edit.
        *   They use `SpUIManager default confirm:` for deletion confirmation.
        *   They call `updatePersonList` after any change to refresh the UI.
        *   The `editPerson` method is careful to call `updatePerson:with:` on the repository to ensure the *original* object in the repository's collection is updated with data from the *edited copy* returned by the dialog.

This provides a basic but functional example of a CRUD application using Spec2 in Pharo. You can extend it by adding more fields, validation, persistence (saving/loading from a file or database instead of the in-memory repository), etc.



aistudio says: Here's a thinking process that leads to the Pharo Spec2 CRUD app example:

1.  **Understand the Request:** The user wants an example of a CRUD (Create, Read, Update, Delete) application built using Pharo Smalltalk and the Spec2 UI framework. This means we need:
    *   A simple domain model (something to CRUD).
    *   A way to store the data (in-memory for simplicity).
    *   A Spec2 UI to interact with the data:
        *   Display a list of items (Read).
        *   Allow adding new items (Create).
        *   Allow editing existing items (Update).
        *   Allow removing existing items (Delete).

2.  **Choose a Simple Domain Model:** What's a classic, easy-to-understand example for CRUD?
    *   Contacts (Name, Email, Phone) - Maybe a bit complex with multiple fields.
    *   Tasks (Description, Done status) - Simple, good.
    *   Notes (Title, Content) - Also simple.
    *   Products (Name, Price) - Simple.
    *   **Let's go with Persons:** Name and Age. It's minimal and relatable.

3.  **Design the Domain Class (`Person`):**
    *   Needs instance variables: `name` and `age`.
    *   Needs accessors (getters/setters) for `name` and `age`.
    *   Needs a `printOn:` method for nice display in lists.
    *   Needs an `initialize` method to set defaults (maybe empty strings/zero age).
    *   Needs comparison methods (`=` and `hash`) if we put them in sets or use them as dictionary keys (though not strictly necessary for this simple list example, it's good practice).

4.  **Design the Data Storage (`PersonRepository`):**
    *   How will we store the `Person` objects? For a simple example, an in-memory `OrderedCollection` is perfect.
    *   Make it a Singleton or a globally accessible class variable/pool dictionary? A Singleton is a common pattern for repositories. Let's use a class-side instance.
    *   What methods does the repository need?
        *   `allPersons`: Get all persons (returns the collection).
        *   `addPerson:`: Add a new person.
        *   `removePerson:`: Remove an existing person.
        *   `updatePerson:with:`: Replace an old person instance with a new one (needed for updates, as we might create a *new* person object in the edit dialog). Or, perhaps better, find the person and update its *state* directly? Let's stick with replacing the instance for now, as it aligns well with editing a *copy* in a dialog. *Correction:* Updating in place is often simpler if the edit dialog modifies the *original* object passed to it. Let's rethink. If the edit dialog gets a *copy*, we need `updatePerson:with:`. If the edit dialog gets the *original*, we just need the UI to trigger a refresh after the edit. Let's assume the dialog works on the original for simplicity in the repository. So, we might not need an explicit `update` method *in the repository* itself if the UI updates the object directly. The UI will just need to refresh the list.
        *   `initialize`: Set up the initial empty collection.
        *   `reset`: Useful for testing/restarting.
        *   `uniqueInstance` / `current`: The Singleton access method.

5.  **Design the Main UI (`PersonBrowser`):**
    *   This will be the main window. It needs to inherit from `SpPresenter`.
    *   **Core Components:**
        *   A list to display the persons (`SpListPresenter`).
        *   Buttons for CRUD actions: Add, Edit, Delete. (`SpButtonPresenter`).
    *   **Instance Variables:**
        *   `listPresenter`: Holds the list widget.
        *   `addButton`, `editButton`, `deleteButton`: Hold the button widgets.
        *   `selectedPerson`: Tracks the currently selected person in the list. Crucial for enabling/disabling Edit/Delete and knowing *what* to edit/delete.
    *   **Layout:** How should the components be arranged? A vertical layout seems reasonable: list on top, buttons below in a horizontal row. `SpBoxLayout newVertical` for the main layout, `SpBoxLayout newHorizontal` for the button row.
    *   **Initialization (`initializePresenters`):**
        *   Create instances of the list and button presenters.
        *   Configure the list: `beMultipleSelection`, `displayBlock:`, `items:`.
        *   Configure the buttons: `label:`, `icon:`, `action:`. Set initial state (Edit/Delete disabled).
    *   **Connecting UI Events:**
        *   List selection change (`whenSelectionChangedDo:`): Update the `selectedPerson` variable and enable/disable Edit/Delete buttons based on whether something is selected.
        *   Button actions (`action:`): Link buttons to methods like `addPerson`, `editPerson`, `deletePerson`.
    *   **Core Logic Methods:**
        *   `updatePersonList`: Refreshes the items in the list presenter by fetching from the repository. Call this initially and after any CUD operation.
        *   `addPerson`: Opens a dialog (`PersonEditor`) to create a new person. If successful, add it to the repository and update the list.
        *   `editPerson`: Opens a dialog (`PersonEditor`) *with the selected person*. If successful (dialog wasn't cancelled), update the repository (or rely on the dialog updating the object directly) and update the list.
        *   `deletePerson`: Confirms deletion. If confirmed, remove the selected person from the repository and update the list.
    *   **Window Setup (`initializeWindow:`):** Set the window title and initial size.
    *   **Default Layout (`defaultLayout`):** Define the layout using `SpBoxLayout`.

6.  **Design the Editor/Dialog UI (`PersonEditor`):**
    *   This dialog is used for both Creating and Editing. It needs to inherit from `SpDialogPresenter`.
    *   **Core Components:**
        *   Input fields for Name (`SpTextInputFieldPresenter`) and Age (`SpSpinnerPresenter` or `SpTextInputFieldPresenter` with validation). Let's use text fields for simplicity first, maybe add a spinner later.
        *   OK and Cancel buttons (`SpButtonPresenter`).
    *   **Instance Variables:**
        *   `person`: The `Person` object being edited (or a new one for creation).
        *   `nameInput`, `ageInput`: Hold the input field presenters.
        *   `okButton`, `cancelButton`: Hold the button presenters.
    *   **Initialization (`initializePresenters`):**
        *   Create instances of the input fields and buttons.
        *   Configure buttons (labels, icons, actions). OK should call `ok`, Cancel should call `cancel`.
    *   **Data Binding/Loading:**
        *   Need a method like `editPerson:` (or maybe just pass the person in the constructor/`openModalWith:` block) to populate the input fields when editing an existing person.
        *   When creating, initialize `person` to `Person new`.
    *   **Layout:** Vertical layout for inputs, horizontal for buttons.
    *   **Saving Logic (`ok` method):**
        *   Read values from `nameInput` and `ageInput`.
        *   *Validation:* Check if age is a valid number. If not, show an error and don't close.
        *   Update the `person` object's `name` and `age`.
        *   Close the dialog with `self accept`.
    *   **Cancel Logic (`cancel` method):**
        *   Close the dialog with `self reject`.
    *   **Window Setup (`initializeWindow:`):** Set the dialog title (e.g., "Add Person" or "Edit Person"). This title should probably be set dynamically based on whether we are adding or editing. Add a `title:` instance variable and setter.
    *   **Entry Point (`openModalFor:title:` class-side method):** A convenient way to open the dialog, passing the person (or `nil` for new) and the title. It handles creating the editor, setting the person/title, opening it modally, and returning the *edited* person if OK was pressed, or `nil` if Cancel was pressed.

7.  **Refine and Implement:**
    *   Write the actual Pharo code for each class (`Person`, `PersonRepository`, `PersonBrowser`, `PersonEditor`).
    *   Add comments.
    *   Use `SpUIManager default inform:` for messages/confirmation.
    *   Use `SpUIManager default request:` for confirmation dialogs (like delete).
    *   Use icons (`SpIconicButtonPresenter`, `self iconNamed:`).
    *   Ensure the list updates correctly after each operation. Pay attention to *when* `updatePersonList` is called.
    *   Consider error handling (e.g., non-numeric age).
    *   Make the `PersonRepository` a proper Singleton using `SoleInstance`.
    *   Structure the code clearly with protocols (`accessing`, `initialization`, `ui building`, `actions`, `updating`, etc.).

8.  **Testing (Mental Walkthrough & Actual):**
    *   Open the browser: `PersonBrowser open`. Does it show an empty list? Are Edit/Delete disabled?
    *   Click Add: Does the editor dialog appear?
    *   Enter data, click OK: Does the dialog close? Does the new person appear in the list?
    *   Enter data, click Cancel: Does the dialog close? Does the list remain unchanged?
    *   Select the new person: Are Edit/Delete enabled?
    *   Click Edit: Does the editor appear with the correct data?
    *   Change data, click OK: Does the list update with the changed data?
    *   Select the person, click Delete: Does a confirmation appear?
    *   Confirm Delete: Does the person disappear from the list? Are Edit/Delete disabled again?
    *   Add multiple people. Select one. Edit. Delete. Does everything work as expected?

9.  **Final Code Structure and Explanation:** Assemble the code snippets into a logical order (Model, Repository, Editor UI, Main UI), add instructions on how to load and run it, and explain the key parts of the code. Emphasize the roles of Spec2 components, layout, event handling, and the connection between the UI and the model/repository. Add notes on potential improvements.
