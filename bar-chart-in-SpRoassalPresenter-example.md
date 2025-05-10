
```smalltalk
"Using SpRoassalPresenter with RSCompositeChart"
| app window barChart chart   data labels|

"Sample data and configuration"
data := #(20 30 50 10 40).
labels := #('A' 'B' 'C' 'D' 'E').

"Create chart"
chart := RSCompositeChart new.
"Configure chart"
chart add: (RSBarPlot new
    x: (1 to: data size) y: data;
    color: Color blue).

chart horizontalTick fromNames: labels.
chart verticalTick numberOfTicks: 5.
chart title: 'Sample Bar Chart'.

barChart := (SpRoassalPresenter new
		canvas: chart canvas;
      yourself).
chart canvas inspect.
chart build.

app := SpPresenter new.
app layout: (SpBoxLayout newVertical
    add: (SpLabelPresenter new 
        label: 'Chart Visualization Example'; 
        yourself)
    height: 30;
    add: barChart;
    yourself).

"Open in a window"
window := app open.
window title: 'Chart in Spec 2'.
window resize: 600@400.
```