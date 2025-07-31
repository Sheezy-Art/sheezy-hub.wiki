# This feature is not implemented yet.
<img src="" height="1000" alt>

# UserScripts

UserScripts let you augment the way Sheezy works by injecting custom code. Sheezy doesn't have built-in support for running UserScripts, so you need a third-party manager such as [Violentmonkey](https://violentmonkey.github.io/) for Chrome and Firefox. You can find UserScripts written by the community on [Greasy Fork](https://greasyfork.org/en/scripts?q=sheezy.art) or write your own.

Writing a UserScript is quite different from writing scripts as part of your own website, this document walks you through some of the differences.

Sheezy includes a global variable that allows you to have deeper integration into page modifications.


## Prerequisites
* A UserScript manager
* At least a basic knowledge of JavaScript programming

## Coding safely

### Ready event
When writing a UserScript, it's important to wait for the page to fully load first. To help you accomplish this, we have provided an event on the `Sheezy` variable that your code can listen to.

If you attempt to run code before the page is fully loaded, your changes will be automatically rolled back.

```js
Sheezy.addEventListener(Sheezy.Ready, () => {
  console.log('Your custom code can now be ran!')
  // Add whatever you want here!

})
```

### Listening to button presses and other events
Unfortunately, due to security reasons, attribute event listeners such as `onclick`, `onmouseenter`, etc. cannot be used. This is because Sheezy implements a [Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) preventing inline JavaScript, such as in `<script>` tags or attribute events like `<button onclick="myFunc()">`. This helps prevent [Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/) attacks.

As a result, code like this *won't* work.
```html
<button onclick="myButtonFunction()">Click</button>
<script>
function myButtonFunction() {
  alert('You clicked me!')
}
</script>
```

Instead, you must use the `addEventListener` function within your UserScript, as opposed to adding attributes such as `onclick`.

*event listener can be added directly on element, or in wrapper div*

## Accessing user data
```js
Sheezy.user
```