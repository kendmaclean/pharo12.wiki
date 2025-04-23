Draft as of April 22, 2025

Okay, let's build this Chicken and Egg administration app using Pharo 12 and Spec2.

**1. Define the `Chicken` Class**

```smalltalk
Object << #Chicken
	slots: { #name . #eggCount };
	package: 'MyChickenFarm'
```

**Explanation:**

*   We create a class named `Chicken` inheriting from `Object`.
*   `instanceVariableNames:` declares two instance variables:
    *   `name`: To store the chicken's name (a String).
    *   `eggCount`: To store the number of eggs laid (an Integer).
*   `package: 'MyChickenFarm'` puts this class into a specific package. Create this package if it doesn't exist (System Browser -> Right-click -> New Package).

**2. Implement Methods for `Chicken`**

Now, add the necessary methods to the `Chicken` class. Select the `Chicken` class in the System Browser and add these methods:

*   **Initialization:**

```smalltalk
initialize
	super initialize.
	eggCount := 0.
	name := 'Unnamed Chicken'.
```

*   **Accessing:**

```smalltalk
name
	^ name

name: aString
	name := aString

eggCount
	^ eggCount
```

*   **Actions:**

```smalltalk
layEgg
	"Increment the egg count for this chicken."
	eggCount := eggCount + 1.
```

*   **Displaying (Useful for debugging and lists):**

```smalltalk
printOn: aStream
	super printOn: aStream.
	aStream
		nextPutAll: ' (';
		nextPutAll: self name;
		nextPutAll: ' - ';
		print: self eggCount;
		nextPutAll: ' eggs)'
```

*   **Convenience Class-Side Creation Method:** Add this to the *class side* of `Chicken` (toggle using the "Instance" / "Class" button in the browser).

```smalltalk
named: aString
	"Create a new chicken with a given name."
	^ self new
		name: aString;
		yourself
```

**3. The Repository (ChickenRepository)

Instance side:

```smalltalk
Object << #ChickenRepository
	slots: { #chickens };
	package: 'MyChickenFarm'
```

Class side:

Class definition
```smalltalk
Object class << ChickenRepository class
	slots: { #UniqueInstance }
```

Class methods
```smalltalk
ChickenRepository class >> initialize
    "Initialize the unique instance when the class is loaded"
    self reset

ChickenRepository class >> reset
    "Reset the unique instance"
    UniqueInstance := nil

ChickenRepository class >> uniqueInstance
    "Return the unique instance of this class"
    UniqueInstance ifNil: [UniqueInstance := self new].
    ^ UniqueInstance
```
Instance methods
```smalltalk
ChickenRepository >> addChicken: aChicken
    chickens add: aChicken.
    ^ aChicken

ChickenRepository >> addTestData
    "Add some sample chickens for testing if repository is empty"
    chickens isEmpty ifTrue: [
        chickens 
            add: (Chicken named: 'Henrietta');
            add: (Chicken named: 'Clucky');
            add: (Chicken named: 'Pecky')
    ]

ChickenRepository >> chickens
    ^ chickens

ChickenRepository >> initialize
    super initialize.
    chickens := OrderedCollection new.
    self addTestData

ChickenRepository >> topChicken
    "Finds the chicken with the most eggs. Returns nil if no chickens."
    chickens isEmpty ifTrue: [^ nil].
    
    ^ chickens detectMax: [:chicken | chicken eggCount]

```


**4. Create the Spec2 Application Presenter**

Now, let's build the UI using Spec2. Create a new class for our application presenter.

```smalltalk
SpPresenter << #ChickenAdminApp
	slots: { #chickens . #chickenList . #nameInput . #addButton . #layEggButton . #topChickenLabel . #selectedChicken };
	package: 'MyChickenFarm'
```

**Explanation:**

*   Subclasses `SpPresenter`, the base class for Spec2 UI components.
*   `instanceVariableNames:`:
    *   `chickens`: An `ObservableList` to hold our `Chicken` objects. Using `ObservableList` helps Spec automatically update the list UI when the collection changes.
    *   `chickenList`: The `SpListPresenter` to display the chickens.
    *   `nameInput`: An `SpTextInputFieldPresenter` for entering a new chicken's name.
    *   `addButton`: An `SpButtonPresenter` to add a new chicken.
    *   `layEggButton`: An `SpButtonPresenter` to record an egg for the selected chicken.
    *   `topChickenLabel`: An `SpLabelPresenter` to display the chicken with the most eggs.
    *   `selectedChicken`: Stores the currently selected `Chicken` object from the list.

**4. Implement Methods for `ChickenAdminApp`**

Add the following methods to `ChickenAdminApp` (instance side):

*   **Initialization:**

```smalltalk
ChickenAdminApp >> initialize
    | repository |
    repository := ChickenRepository uniqueInstance. "repository needs to be assigned before call to initializePresenters"
    chickens := repository chickens.
    super initialize.
```

Class methods

```smalltalk
ChickenAdminApp >> open
    <script>
    ^ self new open

ChickenAdminApp >> resetRepository
    <script>
    ChickenRepository reset.
    self inform: 'Repository has been reset.'

```

*   **Defining Presenters (Core Spec2 setup):**

```smalltalk
ChickenAdminApp >> initializePresenters
    chickenList := self newList.
    nameInput := self newTextInput.
    addButton := self newButton.
    layEggButton := self newButton.
    topChickenLabel := self newLabel.
    
    chickenList
        items: chickens;
        display: [:chicken | chicken name, ' (', chicken eggCount asString, ' eggs)'];
        whenSelectionChangedDo: [:selection | 
            selectedChicken := selection selectedItem.
            self updateLayEggButtonState].
            
    nameInput placeholder: 'New chicken name'.
    
    addButton
        label: 'Add Chicken';
        icon: (self iconNamed: #add);
        action: [self addChicken].
        
    layEggButton
        label: 'Lay Egg';
        icon: (self iconNamed: #glamorousAdd);
        action: [self layEggForSelected];
        disable.
        
    topChickenLabel label: 'Top Chicken: (none yet)'.
    
    self updateTopChickenLabel
```

*   **Defining Layout:**

```smalltalk
ChickenAdminApp >> defaultLayout
    "Arrange the presenters vertically"
    ^ SpBoxLayout newVertical
        add: (SpBoxLayout newHorizontal
                add: nameInput expand: true;
                add: addButton expand: false)
            expand: false;
        add: chickenList expand: true;
        add: layEggButton expand: false;
        add: topChickenLabel expand: false;
        yourself
```

*   **Action Methods (Called by Buttons/Events):**

```smalltalk
ChickenAdminApp >> addChicken
    | chickenName newChicken |
    chickenName := nameInput text asString trimBoth.
    chickenName isEmpty ifTrue: [^ self].
    
    newChicken := Chicken named: chickenName.
    "repository addChicken: newChicken."
    chickens add: newChicken.
    chickenList refresh.

    nameInput text: ''.
    self updateTopChickenLabel
```

```smalltalk
ChickenAdminApp >> layEggForSelected
    selectedChicken ifNil: [^ self].
    
    selectedChicken layEgg.
    chickenList refresh.
    self updateTopChickenLabel

```

*   **UI Update Logic:**

```smalltalk
ChickenAdminApp >> updateLayEggButtonState
    selectedChicken
        ifNil: [layEggButton disable]
        ifNotNil: [layEggButton enable]
```

```smalltalk
ChickenAdminApp >> updateTopChickenLabel
    | topChicken message |
    topChicken := self findTopChicken.
    
    message := topChicken
        ifNil: ['Top Chicken: (none yet)']
        ifNotNil: ['Top Chicken: ', topChicken name, ' (', topChicken eggCount asString, ' eggs)'].
        
    topChickenLabel label: message
```

*   **Helper Method:**

```smalltalk
ChickenAdminApp >> findTopChicken
    "Finds the chicken with the most eggs. Returns nil if no chickens."
    chickens isEmpty ifTrue: [^ nil].
    
    ^ chickens detectMax: [:chicken | chicken eggCount]
```

*   **Class-Side Method to Open the App:** Add this to the *class side* of `ChickenAdminApp`.



**5. How to Use**

1.  **Ensure Package:** Make sure both `Chicken` and `ChickenAdminApp` are in the same package (e.g., `MyChickenFarm`). If you haven't created the package, do so via the System Browser.
2.  **Execute:** Select the code `ChickenAdminApp open` and "Do it" (Ctrl+D or Cmd+D).
3.  **Interact:**
    *   Enter a name in the input field and click "Add Chicken".
    *   Select a chicken from the list. The "Lay Egg" button should become enabled.
    *   Click "Lay Egg". The selected chicken's egg count in the list will update, and the "Top Chicken" label at the bottom will refresh.

This provides a functional UI for managing chickens and tracking the one with the most eggs using Pharo 12 and Spec2.