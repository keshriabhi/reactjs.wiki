Q1. what are CSS modules? and why do we use it?
Ans) Components in react are modular and isolated. we create each component along with its styling to get rendered on the UI. But sometimes what happens is we use the same className for an element in the different component which results in UI behaving unexpectedly. This is where CSS module concept comes into the picture. We create a CSS module specific to a component that will be local to that component. What css module does is create a CSS file with the name file-name.class-name.hash value for each class and a js file which keeps an object of key(actual class) and value(class with hash value). So at last when the component mounts in DOM every component is rendered with perfect style as coded. 
We use a CSS module to avoid global CSS problems. 

Q2. Difference between stateful and stateless components?
Ans) State is a property which we access by extending component module of react. Declaring an state inside our class makes our class-based component stateful whereas, absence of which, makes our component as state-less. That's most simple answer but there's a lot many other difference.

Q3. Difference between props and state?
Ans) props are the data that has been passed to the component it is used in. The parent component while using the child component pass data as attribute which is available for use by that child component. Whereas, State are data that is available locally to a component. State is not allowed to be accessed by any other component. props and state both are objects.