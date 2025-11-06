
                Assignment 11/06/2025


Multiple Choice (MCQ):
 1.React is primarily used for:
 a) Server-side rendering
 b) Styling web pages
 c) Building user interfaces 
d) Managing databases

Answer:- c) Building user interface

 2.JSX allows you to:
 a) Write JavaScript inside CSS files
 b) Write HTML-like code inside JavaScript 
c) Run SQL queries in React
 d) Replace Node.js

 Answer:- b) Write HTML-like code inside JavaScript

 3.Which of the following is true about props?
 a) Props can be modified inside the child component
 b) Props allow data flow from child → parent
 c) Props are immutable and flow parent → child 
d) Props are used to manage component state

Answer :- c) Props are immutable and flow parent → child

 4.In React, event handlers are written in:
 a) snake_case
 b) PascalCase
 c) camelCase 
d) kebab-case

Answer :-  c) camelCase

 5.What does React use for efficient DOM updates?
 a) Shadow DOM
 b) Virtual DOM 
c) Real DOM only
 d) Web Assembly

 Answer :-  b) Virtual DOM 

      shorts Answer 

      6. Write a simple React functional component called HelloWorld that displays “Hello, React!”.


    Answer: 


    import React from 'react';

function HelloWorld() {
  return <h1>Hello, Hello!</h1>;
}

export default HelloWorld;

7. What is the difference between a functional component and a class component?

    Answer:


    	Functional Component:

	. A plain JavaScript function that returns JSX.
    . Uses functions and Hooks (like useState, useEffect).
    . Simpler and easier to read
    . Generally faster due to less overhead.

       Class Component:
    . A JavaScript class that extends React.Component.
    . Uses class syntax and lifecycle methods (like componentDidMount).
    . More verbose and complex.
    . Slightly slower due to class structure.

8. Why should React component names start with a capital letter?


   Answer: 

   . In JSX, React components are written in a syntax that gets transformed into plain JavaScript using the React.createElement API.
   .  if the name starts with a lowercase letter, Babel treats it as a string rather than a component, so we used component name start with uppercase.


9. Explain the difference between JSX and plain JavaScript in React.

  Answer:


  Plain JavaScript:

  In plain JavaScript, creating UI elements involves using DOM manipulation methods like document.createElement(), appendChild(), and setting properties directly. 

  syntax:

  const element = document.createElement('div');
element.textContent = 'Hello, world!';
document.body.appendChild(element);

JSX (JavaScript XML):


. JSX is a syntax extension for JavaScript that allows writing HTML-like code directly within JavaScript files.
.  It is primarily used with React to describe the UI structure in a more intuitive and declarative way.


  syntax:

   const element = <div>Hello, world!</div>;


10. Create a button in React that, when clicked, logs "Button clicked!" to the console.

 import React from 'react';

    function MyButton() {
      const handleClick = () => {
        console.log('Button clicked!');
      };

      return (
        <button onClick={handleClick}>
          Click me
        </button>
      );
    }

    export default MyButton;



    Goal:


    Q:- Why we use React?

    Answer: 

    React is a JavaScript library used for building user interfaces, especially for single-page applications where the user interacts with the web page without requiring a full page reload.

    . Component-Based Architecture: React breaks the UI into independent, reusable components, making development more modular, scalable, and easier to manage.

    . High Performance: It uses a Virtual DOM




   Q:- What is Vite? Why Vite is better than create-react-app

          Answer: 

    Vite is a modern front-end build tool that significantly enhances the development experience for web applications

    . Faster Development Server
    . Optimized Build Process
    . Simpler Configuration
     


        




