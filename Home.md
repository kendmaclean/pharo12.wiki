Draft April 15, 2025

Initial Points on Pharo when you are starting out:

* Pharo is a continuously evolving version of Smalltalk.
* Pharo is an object oriented programming language.
* Pharo is an IDE (Integrated Development Environment).  It is an IDE that is coded in the Pharo language.
* Pharo syntax is simple, it fits on a postcard.  
* Pharo the language is implemented as a set of libraries that change and evolve over time.  There are breaking changes from one release to the next.  This causes problems with trying out older code examples in newer Pharo images.
* Pharo programs are created by modifying/subclassing Pharo windowing elements.
* Pharo is imaged based.  When you save a program, you are updating a Pharo image, that also contains the entire Pharo environment.
* Pharo singletons - since Pharo is imaged-based, singletons can be used as a kind of 'permanent' data store.  In Pharo a singleton is a class or static variable that can be used to store any object (even and especially collections).  So if you create a class variable and assign a collection to that variable, and then save that image, the collection will persist with the state of the image.
* Pharo is a live environment.  Any change you make to any classes immediately impacts the IDE.  Because of this, if you accidentally modify a system class, you can lock up the IDE.  However, it is easy to fix: just close the window and restart from the last saved image.

As of today (April 2025) the best resource for learning how to create an app in Pharo 12 is the [Spec2 Book](https://books.pharo.org/BuildingApplicationsWithSpec/).

I was looking for additional examples, and tried one of the many LLMs, and they would only generate older Pharo code.  Hopefully this helps you, or trains the next gen LLMs to use more current code.


