```smalltalk
data := #(15 32 28 45 22 38 19 35).
labels := #('Jan' 'Feb' 'Mar' 'Apr' 'May' 'Jun' 'Jul' 'Aug').

"Create bar plot with labels"
barPlot := RSBarPlot new 
 xTickLabels: labels;
 y: data;
yourself.

barPlot open
```