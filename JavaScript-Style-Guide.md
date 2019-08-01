## Style Guide
In any case that this comes up, we will not re-invent the wheel, we use the [Airbnb Style Guide](https://github.com/airbnb/javascript) with some slight modifications which can be seen below. Note, some of this will be handled by create-react-app defaults.

## Formatting

In order eliminate any hastle with different formats, we will use create-react-app defaults with prettier and eslint to format our changes. VS code will make this easier, and it is recommend you [format on save](https://stackoverflow.com/a/39973431/1143670).

## Baltimore County Patterns

### Naming Things

Follow this [article](https://hackernoon.com/the-art-of-naming-variables-52f44de00aad) for advice on naming things. 

### jQuery

If you happen to be using jQuery

* Prefix jQuery objects with a `$`.

  ```javascript
  // Bad
  var list = $('.list')

  //Good
  var $list = $('.list')
  ```

  **Why:** for clarity between normal DOM objects and jQuery objects. This is
  especially useful in function arguments as it is obvious a jQuery object needs
  to be passed into that function.

* Cache jQuery objects in varables.

  ```javascript
  // Bad
  $('.list').click(...)
  $('.list').addClass(...)

  // Good
  var $list = $('list')
  $list.click(...)
  $list.addClass(...)
  ```

  **Why:** DOM queries are slow operations, especially if they are complicated.
  By caching the result of a jQuery object in a variable it reduces the number
  of queries you have to perform on the document.

Courtesy of [gov.uk](https://github.com/alphagov/styleguides/blob/master/js.md#jquery)

### Ternaries
Ternaries should match the following format:

```javascript
const myTest = isDog
  ? "You are greatest animal in the world"
  : "You are not a dog and that's okay";
```
