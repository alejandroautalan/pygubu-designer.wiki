# Overview
Rapid Application Development, [RAD](https://en.wikipedia.org/wiki/Rapid_application_development), is an iterative approach to software development intended for applications with Graphical User Interface, a GUI. Notice in the diagram that UserDesign and Construction overlap; the pygubu-designer fills that gap. The first step to starting a new version of an application is to redo Requirements Planning.

![RADModel](https://user-images.githubusercontent.com/8467919/158506074-93ebcb01-382d-4d14-b6ab-f3bd74aba50c.JPG)

_Sourced from the RAD page link above._

There are many other [software development processes](https://en.wikipedia.org/wiki/Software_development_process), where pygubu-designer can be helpful, so don't hesitate to try it.

# Design-Code Iteration
Many times, your designer and programmer will team up and repeat the following:
1. choose the next aspect of the requirements to work on
1. use pygubu-designer to modify the GUI's design; start by loading your *.ui file
1. use pygubu-designer to generate fresh boilerplate code; save your *.ui file and your generated *.py code
1. reconnect your existing custom code to the new boilerplate **(How? Add instructions for this.)**
1. modify and add to your custom code