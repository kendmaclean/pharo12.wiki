# Charts with RSBarPlot in Spec2
## Start with RSBarPlot

```smalltalk
| data barPlot |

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

## Add an RSCompositeChart

```smalltalk
| data barPlot chart |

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

chart := RSCompositeChart new
    add: barPlot;
    yourself.

chart open.
```

This works, but you lose your x-axis labels.  To get your labels, need to add them to the RSCompositeChart object.

```smalltalk
| data barPlot chart |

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
"barPlot horizontalTick fromNames:  (data collect: #key)." "gets overridden by RSCompositeChart"

chart := RSCompositeChart new
    add: barPlot;
    yourself.

chart horizontalTick fromNames:  (data collect: #key).

chart open.

```

Why does it work this way?  So you can add multiple RSBarPlots or RSLinePLots to the same chart, and only need to update a single set of x-axis labels.

```smalltalk
| data barPlot linePlot chart |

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
linePlot := RSLinePlot new
    y: (data collect: #value);
    yourself.

chart := RSCompositeChart new
    add: barPlot;
    add: linePlot;
    yourself.

chart horizontalTick fromNames:  (data collect: #key).

chart open.

```

You can also put the RSCompositeChart in an RSCanvas, even though it is not strictly a shape (you cannot put an RSBarPlot directly in an RSCanvas because it is not a Roassal Shape object).  Generally, RSCompositeChart is a higher level container, and can deal with RSBarPlots and RSLinePlots, whereas RSCanvas is a container for more basic shapes like RSBox or RSCircle.  

Using RSCanvas as your container allows you to add interactions to the canvas (uses "@").

```smalltalk
| data canvas barPlot chart |

"Create sample data - array of associations"

data := {
    'Apples' -> 120.
    'Oranges' -> 85.
    'Bananas' -> 97.
    'Grapes' -> 65.
    'Pears' -> 72.
}.

canvas := RSCanvas new.

"Create the bar plot"
barPlot := RSBarPlot new
    y: (data collect: #value);
    yourself.

chart := RSCompositeChart new
    container: canvas;
    add: barPlot;
    yourself.

chart horizontalTick fromNames:  (data collect: #key).
chart
    extent: 500@400;
    build.

canvas @ RSCanvasController.
canvas open.

```

What if you want to put it in a Spec2 Presenter?  SpRoassalPresenter acts as the go between for Roassal3 and Spec2, and has its own RSCanvas object (called roassalCanvas in this particular example)

```smalltalk
| data presenter barPlot |
"Create sample data - array of associations"

data := {
    'Apples' -> 120.
    'Oranges' -> 85.
    'Bananas' -> 97.
    'Grapes' -> 65.
    'Pears' -> 72.
}.

presenter := SpRoassalPresenter new.

"Create the bar plot"
barPlot := RSBarPlot new
    y: (data collect: #value);
    yourself.

chart := RSCompositeChart new
    container: canvas;
    add: barPlot;
    yourself.

chart horizontalTick fromNames:  (data collect: #key).

"Set the chart on the presenter using the script: method"
presenter script: [ :roassalCanvas |
    chart container: roassalCanvas.
    roassalCanvas @ RSCanvasController.
    chart build.
].

presenter open.

```

Simplifying it further to just the RSBarPLot being added to the presenter:

```smalltalk
| data presenter barPlot |
"Create sample data - array of associations"

data := {
    'Apples' -> 120.
    'Oranges' -> 85.
    'Bananas' -> 97.
    'Grapes' -> 65.
    'Pears' -> 72.
}.

presenter := SpRoassalPresenter new.

"Create the bar plot"
barPlot := RSBarPlot new
    y: (data collect: #value);
    yourself.

barPlot horizontalTick fromNames:  (data collect: #key).

"Set the chart on the presenter using the script: method"
presenter script: [ :roassalCanvas |
    barPlot container: roassalCanvas.
    roassalCanvas @ RSCanvasController.
    barPlot build.
].

presenter open.

```