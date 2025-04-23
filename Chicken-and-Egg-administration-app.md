Draft as of April 22, 2025

Okay, let's build this Chicken and Egg app managing chickens and tracking the one with the most eggs using Pharo 12 and Spec2.

**1. Define the Data Model (Chicken)**

```smalltalk
Object << #Chicken
	slots: { #name . #eggCount };
	package: 'MyChickenFarm'
```

Convenience Class-Side Creation Method

```smalltalk
Chicken class >> named: aString
	"Create a new chicken with a given name."
	^ self new
		name: aString;
		yourself
```

Add accessor methods, initialization, and a helper method:

```smalltalk
Chicken >> initialize
	super initialize.
	eggCount := 0.
	name := 'Unnamed Chicken'.

Chicken >> name
	^ name

Chicken >> name: aString
	name := aString

Chicken >> eggCount
	^ eggCount

Chicken >> layEgg
	"Increment the egg count for this chicken."
	eggCount := eggCount + 1.

Chicken >> printOn: aStream
	super printOn: aStream.
	aStream
		nextPutAll: ' (';
		nextPutAll: self name;
		nextPutAll: ' - ';
		print: self eggCount;
		nextPutAll: ' eggs)'
```


**2. The Repository (ChickenRepository)**

```smalltalk
Object << #ChickenRepository
	slots: { #chickens };
	package: 'MyChickenFarm'
```

Class side:

```smalltalk
Object class << ChickenRepository class
	slots: { #UniqueInstance }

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

Instance side:

```smalltalk
ChickenRepository >> initialize
    super initialize.
    chickens := OrderedCollection new.
    self addTestData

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

ChickenRepository >> topChicken
    "Finds the chicken with the most eggs. Returns nil if no chickens."
    chickens isEmpty ifTrue: [^ nil].
    
    ^ chickens detectMax: [:chicken | chicken eggCount]

```


**3. Create the Application (ChickenAdminApp)**

```smalltalk
SpPresenter << #ChickenAdminApp
	slots: { #chickens . #chickenList . #nameInput . #addButton . #layEggButton . #topChickenLabel . #selectedChicken };
	package: 'MyChickenFarm'
```

Class side:

```smalltalk
ChickenAdminApp class >> open
    <script>
    ^ self new open

ChickenAdminApp class >> resetRepository
    <script>
    ChickenRepository reset.
    self inform: 'Repository has been reset.'

```

Instance side:

```smalltalk
ChickenAdminApp >> initialize
    | repository |
    repository := ChickenRepository uniqueInstance. "repository needs to be assigned before call to initializePresenters"
    chickens := repository chickens.
    super initialize.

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

ChickenAdminApp >> layEggForSelected
    selectedChicken ifNil: [^ self].
    
    selectedChicken layEgg.
    chickenList refresh.
    self updateTopChickenLabel

ChickenAdminApp >> updateLayEggButtonState
    selectedChicken
        ifNil: [layEggButton disable]
        ifNotNil: [layEggButton enable]

ChickenAdminApp >> updateTopChickenLabel
    | topChicken message |
    topChicken := self findTopChicken.
    
    message := topChicken
        ifNil: ['Top Chicken: (none yet)']
        ifNotNil: ['Top Chicken: ', topChicken name, ' (', topChicken eggCount asString, ' eggs)'].
        
    topChickenLabel label: message

ChickenAdminApp >> findTopChicken
    "Finds the chicken with the most eggs. Returns nil if no chickens."
    chickens isEmpty ifTrue: [^ nil].
    
    ^ chickens detectMax: [:chicken | chicken eggCount]
```

**4. How to Use**

Run: Open a Playground. Type "ChickenAdminApp open" and "Do it" (Ctrl+D).
