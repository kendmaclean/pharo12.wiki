"Bar Chart with RSBarPlot using Associations in Spec2"

```smalltalk

SpPresenter << #SimpleChartPresenter
	slots: { #roassalPresenter };
	package: 'MyChart-barplot5'

initializePresenters
    roassalPresenter := self newRoassal. "creates an SpRoassalPresenter object that can be used by Spec"
    self buildChart.

defaultLayout
    ^ SpBoxLayout newVertical
        add: roassalPresenter;
        yourself

buildChart
    | chart data rsCanvasObject |
    data := (1 to: 5) collect: [ :i | 10 + (50 atRandom) ].
    
    chart := RSCompositeChart new.
    chart add: (RSBarPlot new x: (1 to: data size) y: data).
    rsCanvasObject := chart build.
    roassalPresenter canvas: rsCanvasObject.

```
How to Run

Open a Playground. Type "SimpleChartPresenter new open" and "Do it" (Ctrl+D).