"Bar Chart with RSBarPlot using Associations in Spec2"

```smalltalk

"Create sample data - array of associations"
data := {
    'Apples' -> 120.
    'Oranges' -> 85.
    'Bananas' -> 97.
    'Grapes' -> 65.
    'Pears' -> 72.
}.

"Create the bar plot"
barPlot := RSBarPlot new
    y: (data collect: #value);
    yourself.
barPlot horizontalTick fromNames:  (data collect: #key).
barPlot open
```