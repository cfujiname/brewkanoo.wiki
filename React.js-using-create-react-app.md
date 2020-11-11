# React.js

- Code written in React is run by the client
- Is the V in MVC
- Components can have a state: how components render and behave
- Events can dynamically update the state
- Application Level State: to be shared with multiple components using an external state manager or React context API

## Create-react-app

- CLI tool
- Uses Webpack
- Dev server and hot reload
- If you run npm run build: compiles the code to something browser can read

## Components

Example:
```
Class Post extends React.Component {
  state = {
  title: "Post 1",
  body: "This is my post"
  }

  render() {
    return (
      <div>
        <h3>{ this.state.title }</h3>
        <p>{ this.state.body }</p>
      </div>
    )
  }
}
```
- the code that looks like HTML is jsx (easier way to write JS to be put in the browser)

## Installing Node.js and React Developer Tools

```
npx create-react-app .
```
- the 'dot' means you want to generate in the folder you are in
- in package.json, you have three dependencies: react (the library itself), react-dom (loading components in the browser) and react-scripts (dev server that enables to compile the application, run tests)
-- in the same file in scripts: start (starts dev server), build (compiles the code into something browser can read - before deploying, you run npm run build), tests (for tests), eject (if you want to eject and do the Webpack file yourself)
- in public/index.html: everything runs from here - it is a single page app.
-- the <div> in this file the 'root' is the output for all the react stuff we build. It is basically the entire application!
-- if using bootstrap cdn, needs to be in this file inside the <head>
- in src/index.js: entry point to react, on the top, we import the things needed
```
ReactDOM.render(<App />, document.getElementById('root'));
```
- the 'app component' that is being loaded is App.js

## npm start

- this runs the server - take a look at your page, it still has the React main page showing
- delete the files you don't need in your project: 
-- index.css and where it is importing
-- logo.svg and where it is importing
-> App.js

- to customize, keep the main div and delete what is inside it
- create a h1 and insert the name of your app
-> App.css

- you can customize your css here

## src/components

- create a folder inside src called components
- inside the components folder, create a file that is the name of the component you want to work on, ex: Todos.js (capilatised as per convention)
- copy and paste what is inside App.js and delete unnecessary lines like import App.css
- change the name of the class to the same name of the file as well as the export
- change the h1 to the name of the component
- delete className in the div and leave as a plain div
- back to App.js, import the component you created like so, underneath the import React:
```
import Todos from './components/Todos';
```
- to embed this component in the main App.js, create (with the space before slash) and place inside main div:
```
<div className='App'>
  <Todos />
</div>
```
* note: different components have their own state, sometimes this state needs to be accessed by other components
* for this, your component state that will feed the other components needs to be in the main App components
* you need to add the state in the main class like so, using JS object:
```
class App extends Component {
  state = {
    todos = [
      {
        id: 1,
        title: 'Clean floor',
        completed: false
      },
      {
        id: 2,
        title: 'Clean fridge',
        completed: false
      },
      {
        id: 3,
        title: 'Clean window',
        completed: false
      }
    ]
  }
}
```

- if using a database, the id will be the database id you set up
- to test how the state behaves, go underneath render:
```
render() {
  console.log(this.state.todos)
...code ommited for brevity...
}
```
- open the console on the browser and see the todos / or use the react tools and you can also see the state
- delete the console.log 
- to pass to the web app main page, you need to pass the state inside the <Todos /> like so:
```
<Todos todos={ this.state.todos }/>
```
- here, we are taking the todos in the state and passing to the Todos component as a prop
- to access this within the component, go back to Todos.js
- check the props by console.log(this.props.todos) after the render(), so you can see what happens in the React console, then delete it
- .props access the state from App.js

## Todos.js

- we now need to loop through the array of todos to output the actual title or text or what we want 
- use the map function to do it:
```
return this.props.todos.map((todo) => (
  <h3>{ todo.title )</h3>
));
```
- for each todo object, we want to return a property in jsx (what we display in the browser, in this case, h3)
- in this case, for each todo object, we want to print out the title property
- but that is not enough for the project (we don't want just the title), so we want to create a new component to be shown

## /components/TodoItem.js

- create the file above inside components
- install in VS Code the ES7 React/Redux/GraphQL/React-Native-snippets to help quickly generate components
- generate a component with rce tab inside your file
- it creates the structure for the component

## Todos.js

- import the TodoItem
- replace the h3 with because we want the todo item to be displayed:
```
import TodoItem from './TodoItem';
...
<TodoItem todo={ todo } />
```

## TodoItem.js

- pass the prop in a p inside the div
```
<p>{ this.pros.todo.title }</p>
```
- in the console, you will see a warning that says there needs to be a key 
- so we need to pass this key 

## Todos.js

- pass the key like so:

```
<TodoItem key={ todo.id } todo={ todo } />
```
### Props

- the Todo Component has a props of todos
- we need to pass that as a PropType
- for this, we need to add the following line:
```
import PropTypes from 'prop-types';
```
- and it needs to be defined and required, so outside of the class and above export:
```
Todos.propTypes = {
  todos: PropTypes.array.isRequired
}
```
- name of class .propTypes which will be an array of objects of props
- we have the prop todos that is an array of objects and it has to be required

## TodoItem.js

- the TodoItem also has a prop of todo
- import the PropTypes and require:
```
import PropTypes from 'prop-types';
...
TodoItem.propTypes = {
  todo: PropTypes.object.isRequired
}
```
- here, todo is not an array, it is a single object

### Styling

- you can use jsx single line styling like so:
```
<div style={{ backgroundColor: '#ffffff' }}>
```
- OR set the styling as a const like so:
```
<div style={ itemStyle }>
...
// before export
const itemStyle = {
  backgroundColor: '#ffffff'
}
```
- HOWEVER, to be able to change the background color depending on the status of the todo, we need to pass a function:
```
<div style={ this.getStyle() }>
// delete the const itemStyle
```
- and add the function before the render():
```
getStyle = () => {
  return {
    backgroundColor: '#ffffff',
    padding: '10px',
    borderBottom: '1px #ccc dotted',
    textDecoration: this.props.completed ? 'line-through' : 'none'
  }
}
```
- if this prop is completed (set to true), line-through the todo, otherwise, don't change the todo
- now we can add a checkbox to each todo inside p with an event:
```
  <input type='checkbox' onChange={ this.props.toggleComplete } /> {' '} // this here is just a space between the checkbox and text 
```
- type is checkbox and when the user marks it as complete, the method toggleComplete is called and changes the todo
- the method actually has to be called in our main App.js because our state is in there, and that's why we are passing a .props to the event

## Todos.js

- pass a .props.toggleComplete inside the TodoItem tag:
```
<TodoItem key={ todo.id } todo={ todo } toggleComplete = { this.props.toggleComplete } />
```
- and attach toggleComplete to the Todos in App.js

## App.js
```
<Todos todos={ this.state.todos } toggleComplete={ this.toggleComplete }/>
```
- note that here we don't need the props as the state is declared in this class
- now we need to be able to change the completed status of each todo to be able to see the line-through

## TodoItem.js
- implement the bind function to bind the id to the todo - to be able to know which todo was complete
```
  <input type='checkbox' onChange={ this.props.toggleComplete.bind
  (this, this.props.todo.id) } /> {' '} 
  { this.props.todo.title }

```
- HOWEVER, it is annoying to always pass the this.props.todo, so we wrap it in a const (destructuring):

```
render()
  const { id, title } = this.props.todo;

...
<input type='checkbox' onChange={ this.props.toggleComplete.bind
  (this, id) } /> {' '} 
  { title }
```
- now we need to implement the toggleComplete method in App.js

## App.js
- above render() we will setState:

```
toggleComplete = (id) => {
  this.setState({ todos: this.state.todos.map(todo => {
    if(todo.id === id) {
      todo.completed = !todo.completed
    } 
    return todo;
 }) });
}
```
- state is an object and we want to look at it as a whole, we want to change something within todos
- we need to match the id passed in the method
- if the id of the todo matches the id passed in the method, todo.completed should be the opposite status of the actual todo (toggle)
- we don't want to hardcode the true statement otherwise it will be true forever
- check on react console to see how dynamically it changes from true to false :) 
- now we want to be able to delete a todo

## TodoItem.js

- to delete a todo, we can add a button like so underneath the { title }:

```
<button style={btnStyle}>x</button>
```
- and before export:
```
const btnStyle = {
  background: '#fff000',
  color: '#fff',
  border: 'none',
  padding: '5px 9px',
  borderRadius: '50%',
  cursor: 'pointer',
  float: 'right' 
}
```
- we need to add an event to the button, so when clicked, it does something (delete, in this case)

```
<button onClick={ this.props.delTodo.bind(this, id) } style={btnStyle}>x</button>
```
- we need to pass it to the Todo.js and App.js

## Todos.js
- after the toggleComplete method
```
delTodo={ this.props.delTodo } 
```
## App.js
- same thing without props
```
delTodo={ this.delTodo } 
```
- and before render():
```
delTodo = (id) => {
  this.setState({ todos: [...this.state.todos.filter(todo => todo.id !==id)] });
}
```
- ... is spread operator do copy everything that is inside todos, then filter the todos where id is not equal to the id that is passed in the delTodo method

## components/layout/Header.js to style header

- create the folder layout and the Header.js file
- Header.js will be a function based component instead of a class based as the other ones
- rfc tab to create the skeleton
- a function component is basically one return, so no need to render as its functionality is indeed to render
```
import React from 'react';

function Header() {
  return (
    <header>
      <h1>Todo List</h1>
    </header>
  )
}

export default Header;
```
- and bring that into App.js

## App.js
- underneath import React
```
import Header from './components/layout/Header';
```
- and inside render, above Todos tag
```
<Header />
```
## Header.js
- add styling
```
import React from 'react';

function Header() {
  return (
    <header style={ headerStyle }>
      <h1>Todo List</h1>
    </header>
  )
}

const headerStyle = {
  background: '#333',
  color: '#fff',
  textAlign: 'center',
  padding: '10px',
}

export default Header;
```
- header style assigns a variable headerStyle

## components/AddTodo.js

- create the file above inside components to create the functionality of adding todos
- it will be a class based component, so use rce tab
```
import React, { Component } from 'react';

export class AddTodo extends Component {
  render() {
    return (
      <form style={{ display: 'flex' }}>
        <input 
          type='text 
          name='title' 
          placeholder='Add todo...'
          style={{ flex: '10', padding: '5px' }}
        /> 
        <input 
          type='submit' 
          value='Submit'
          className='btn'
          style={{ flex: '1' }}
        />
      </form>
    )
  }
}

export default AddTodo;
```
- import this file in App.js

## App.js

```
import AddTodo from './components/AddTodo';
```
- in render(), between Header and Todos:
```
<AddTodo />
```
- and wrap Header, AddTodo and Todos in a container underneath the div className App
```
<div className='container'>
  <Header />
...blabla
</div>
```

## App.css
- format your div container here
```
.container {
  padding: 0 1rem;
}
.btn {
  display: inline-block;
  border: none;
  background:grey;
  color: white;
  padding: 7px, 20px;
  cursor: pointer;
}
.btn:hover {
  color: #666;
}
```
- now we need to add the field for the form, which usually will be a state for the component

# AddTodo.js
