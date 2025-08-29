"Updatable Bar Chart with RSBarPlot using Spec2"

```smalltalk

SpPresenter << #ChartUpdateExample6
	slots: { #chartPresenter . #updateButton };
	package: 'MyApp-Examples'

initializePresenters
    chartPresenter := self instantiate: SpRoassalPresenter.
    updateButton := self newButton
        label: 'Update';
        action: [ self renderChart ];
        yourself.
    
    "Initial chart rendering"
    self renderChart.

defaultLayout
    ^ SpBoxLayout newVertical
        add: chartPresenter expand: true;
        add: updateButton height: 30;
        yourself

renderChart
    chartPresenter script: [ :canvas | 
        | chart bars |
       
        chart := RSCompositeChart new.
        bars := RSBarPlot new
            y: ((1 to: 6) collect: [ :i | 60 atRandom ]).
        chart add: bars.
        chart xlabel: 'Items'.
        chart ylabel: 'Value'.
        chart title: 'My Bar Chart'.
        chart horizontalTick fromNames: #('2000' '2001' '2002' '2003' '2004' '2005').
        
        chart build.
        chart canvas @ RSCanvasController new.
        
        canvas addAll: chart canvas shapes.
        canvas camera zoomToFit.
        canvas
    ].

```
How to Run

Open a Playground. Type "ChartUpdateExample6 new open" and "Do it" (Ctrl+D).

Alternative rederChart: 

```smalltalk

renderChart
    | chart bars |
        chart := RSCompositeChart new.
        bars := RSBarPlot new
            y: ((1 to: 6) collect: [ :i | 60 atRandom ]).
        chart add: bars.
        chart xlabel: 'Items'.
        chart ylabel: 'Value'.
        chart title: 'My Bar Chart'.
        chart horizontalTick fromNames: #('2000' '2001' '2002' '2003' '2004' '2005').
        
        chart build.
        chart canvas @ RSCanvasController new.


    chartPresenter script: [ :canvas | 
        canvas addAll: chart canvas shapes.
        canvas camera zoomToFit.
        canvas
    ].

```