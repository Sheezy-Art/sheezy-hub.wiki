# This feature is not implemented yet.
<img src="" height="1000" alt>

# UserScripts

## Coding safely

When writing a UserScript, it's important to wait for the page to fully load first. To help you accomplish this, we have provided an event on the `Sheezy` variable that your code can listen to.

If you attempt to run code before the page is fully loaded, your changes will be automatically rolled back.

```js
Sheezy.addEventListener(Sheezy.Ready, () => {
  console.log('Your custom code can now be ran!')
  // Add whatever you want here!

})
```

## Listening to clicks (and other events)
Unfortunately, due to security reasons, attribute event listeners such as `onclick`, `onmouseenter`, etc. cannot be used.

```html
<!-- Bad! -->
<button onclick="myButtonFunction()">Click</button>
<script>
function myButtonFunction() {
  alert('You clicked me!');
}
</script>
```

The proper way to do this is by using event listeners.

*event listener can be added directly on element, or in wrapper div*

## Accessing user data
```js
Sheezy.user
```