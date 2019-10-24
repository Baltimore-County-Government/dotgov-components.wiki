This is where we describe how we name things (hopefully well).

## Arrays

Arrays will be described as best as possible, with the suffix of `s` to denote there are multiple items.

**Examples**:

```js
// okay maybe
const names = ['Bob', 'Joe', 'John']; // okay maybe

const petNames = ['Bob', 'Joe', 'John']; // good 
```

```js
// bad
const items = [{ type: 'cat', 'name': 'Bob'}, { type: 'dog', 'name': 'Joe'}, { type: 'rhino', 'name': 'John'}] // bad

// good
const pets = [{ type: 'cat', 'name': 'Bob'}, { type: 'dog', 'name': 'Joe'}, { type: 'rhino', 'name': 'John'}] // good
```

## Working with the DOM

Often times we will use methods like `document.getElementById`, `document.getElementsByClassName` and `document.querySelectorAll` which return an HTMLCollection and NodeList respectively. We use the suffixes `Elm` for a single element and `Elms` for a collection of elements or nodes. This helps us distinguish these collections from arrays and objects.

**Examples**:

### Single Element

```js
const button = document.getElementById("submit-button"); // bad

const submitButton = document.getElementById("submit-button"); // better 

const submitButtonElm = document.getElementById("submit-button"); // better 
```

### HTMLCollection

```js
const buttons = document.getElementsByClassName("accordion-button"); // bad

const accordionButtons = document.getElementsByClassName("accordion-button"); // better 

const accordionButtonElms = document.getElementsByClassName("accordion-button"); // better 
```

### NodeList

```js
const buttons = document.querySelectorAll(".accordion-button[disabled]"); // bad

const disabledAccordionButtons = document.querySelectorAll(".accordion-buttonn[disabled]"); // better 

const disabledAccordionButtonElms = document.querySelectorAll(".accordion-buttonn[disabled]"); // better 
```
