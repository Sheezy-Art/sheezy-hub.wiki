# This feature is not implemented yet.
<img src="" height="1000px;">

> 
> [!NOTE]
> This page describes a future feature and is not implemented in any way.
>

# Coding safely

When writing a user script, it's important to wait for the site to fully load first. To help you accomplish this, we have provided a event on the `Sheezy` variable that your code can listen to.

If you attempt to execute code before the site is fully loaded, your changes will automatically be rolled back.

## Promises
```js
Sheezy.waitFor(Sheezy.Events.Ready).then(() => {
  console.log('The site is now ready to execute your custom code!');
  // Add whatever you want here!

});
```

## Async/Await
```js
async function main() {
  await Sheezy.waitFor(Sheezy.Events.Ready);
  console.log('The site is now ready to execute your custom code!');
  // Add whatever you want here!

}

// Make sure to call your main function!
main();
```

# Accessing user data
```js
Sheezy.user
```