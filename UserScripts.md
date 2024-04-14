# This feature is not implemented yet.
<img src="" height="1000px;">

> 
> [!NOTE]
> This page describes a future feature and is not implemented in any way.
>

# Coding safely

When writing a user script, it's important to wait for the site to fully load first. To help you accomplish this, we have provided an event on the `Sheezy` variable that your code can listen to.

If you attempt to execute code before the site is fully loaded, your changes will automatically be rolled back.

```js
window.Sheezy.addEventListener(window.Sheezy.Events.Ready, () => {
  console.log('The site is now ready to execute your custom code!');
  // Add whatever you want here!

});
```

# Listening to button clicks
Unfortunately, due to security reasons, attribute event listeners such as `onclick`, `onmouseenter`, etc. cannot be used.

```html
<button onclick="myButtonFunction()">Click</button>
<script>
function myButtonFunction() {
alert('You clicked me!');
}
</script>
```

# Accessing user data
```js
Sheezy.user
```