This is where we describe how we name things (hopefully well).

## Collections of Things

### Arrays

Arrays will be described as best as possible, with the suffix of `s` to denote there are multiple items.

**Example**:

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