Okay, let's build a simple monthly sales app that graphs the totals in a BarPlot using Pharo 12.

**1. Define the Data Model (Chicken)**

```smalltalk
Object << #SalesMonthlyReport
	slots: { #salesData . #table . #button . #monthlyTotals };
	package: 'MySalesApp'
```

Add methods:

```smalltalk
SalesMonthlyReport >> initialize
   monthlyTotals := OrderedDictionary new.
	self loadData.
	super initialize.
	self showBarPlot.

SalesMonthlyReport >> loadData
    | salesEntries |
    
    salesEntries := self sampleData.
    self monthlySalesTotals: salesEntries.

SalesMonthlyReport >> monthlySalesTotals: salesCollection

   salesCollection do: [ :entry |
        | monthKey |
        monthKey := entry date asString.
        monthlyTotals 
            at: monthKey
            put: (monthlyTotals at: monthKey ifAbsent: [0]) + entry amount
    ].

SalesMonthlyReport >> showBarPlot
    |  barPlot sortedMonthlyTotals |

    sortedMonthlyTotals := (monthlyTotals associations sorted: [ :a :b | a key < b key ]) asOrderedDictionary.

	 barPlot := RSBarPlot  new.
	 barPlot y: sortedMonthlyTotals values.
	 barPlot color: Color green.
	 barPlot xTickLabels: sortedMonthlyTotals keys.
	 barPlot open.


```
create sample data:

```smalltalk
SalesMonthlyReport >> sampleData
	| data |
	data := OrderedCollection new.
	data add: (SalesEntry new date: (Date year: 2018 month: 9 day: 28) monthIndex; amount: 100; yourself).
		data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 28) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 15) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 3) monthIndex; amount: 100; yourself).

	data add: (SalesEntry new date: (Date year: 2018 month: 7 day: 28) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 4 day: 28) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 4 day: 28) monthIndex; amount: 100; yourself).
		data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 28) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 15) monthIndex; amount: 100; yourself).
	data add: (SalesEntry new date: (Date year: 2018 month: 1 day: 3) monthIndex; amount: 100; yourself).
	
	^ data
```

**2. How to use**

Run: Open a Playground. Type "ChickenAdminApp open" and "Do it" (Ctrl+D).
