# Layer View
A global, static class that is a React/Reagent/hiccup component, Vibrashank, provides all the framework resources.

This static class, the Vibrashank component, owns a cursor that it offers the following getters and setters to:
* `.data.get([some-cursor-path], [some-component-instance])`
* `.data.set([some-cursor-path], [some-value], [some-component-instance]`
* `.fetch([some endpoint], [some-cursor-path], /*optional*/ [some-update-type] /*optional*/ )`

A Vibrashank App (the "App") is entered in hiccup format as a child of the Vibrashank component.

A list of cursor paths to the global cursor is provided to Vibrashank (the Vibrashank component) as a React 'prop' of type `Array`, called `appProps`. 

# Sequence View

## Initialization
At initialization time of the Vibrashank app, the Vibrashank component dereferences all the values of the various cursor locations specified in `appProps`, initializes its child, the App, with these values.

## Run-Time

### Local Get-Set
Anytime an App or App sub-component wishes to get the application data (including ui state, if any), it uses `Vibrashank.data.get`.  Vibrashank will throw an error if the data does not have a parent named with the same React `displayName` in lowercase as the calling component and does not have itself its own name as such.  Vibrashank enforces this by requiring a valid React/Reagent component as a parameter to `get`, and checking its `displayName` property, as well as (if possible) verifying that this component is a child of itself.
Anytime an App or App sub-component wishes to update the application data (including ui state, if any), it uses `Vibrashank.data.set`, with the same encapsulation constraints described above.  
Anytime a successful `Vibrashank.data.set` call is made, the `Vibrashank` component calls React `.forceUpdate` on itself, triggering the whole app to re-render.