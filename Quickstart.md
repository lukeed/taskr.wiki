## _Fly_ Quickstart
> [Scroll to the bottom](#screencast) for the screencast.

This tutorial will guide you through installing _Fly_ and running a simple task. 

1. First let's create a sample directory:

  ```
  mkdir try_fly
  cd try_fly/
  ```

2. Start a new node project and install _Fly_:

  ```
  npm init 
  ...
  npm i fly
  ```

3. Check _Fly_ was installed correctly:

  ```
  fly -h
  ```

> If you can't run Fly is because your `node_modules/.bin` is not in your `$PATH`. You can either add it in POSIX shell `PATH=$PATH:node_modules/.bin` or in [fish](fishshell.com) `set PATH $PATH node_modules/.bin` or install Fly globally `npm i -g fly`.

4. Let's create the simplest task. Copy a file to a backup directory:

  ```
  $EDITOR flyfile.js
  ```

<!--  > Flyfiles can be written in ES5/[6](/examples/Flyfile.babel.js)/[7](/examples/Flyfile7.babel.js) and [other](https://github.com/jashkenas/coffeescript/wiki/List-of-languages-that-compile-to-JS) variants. -->

  > **Note:** Flyfiles can only be written in ES5, for now. 
  > There are concrete and immediate plans for a `fly-esnext` extension that will enable ES6 and ES7 support.

  ```js
  module.exports.default = function * () {
    yield this
      .source("secret")
      .target("backup")
  }
  ```

5. Make sure there is a file to copy.

  ```
  echo 42 > secret
  ```

6. Quick check whether _Fly_ is properly reading our Flyfile:

  ```
  fly -l

  Available Tasks
    default
  ```

7. Run _Fly_:

  ```
  fly
  [23:51:52] Flying with /Users/$USER/.../try_fly/flyfile.js...
  [23:51:52] Starting "default"
  [23:51:52] Finished "default" in 14 ms
  ```

8. Confirm the filed was copied to the backup directory:
 
  ```
  cat backup/secret
  42
  ```

9. That's it. See the [documentation](https://github.com/flyjs/fly/blob/master/docs/README.md) / [wiki](https://github.com/flyjs/fly/wiki) to learn more about Fly and how to write Flyfiles.


## About Generators and Tasks

Every task inside your Flyfile is defined as a [generator function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*), hence the `function*` syntax. Like other functions, a generator runs from top to bottom, but unlike other functions, they can be exited and reentered at any time.

This behavior is usually controlled using the [`yield`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) keyword and an [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) object which the generator function returns the first time it is called. 

You never use the iterator object in Fly, but you do use `yield` to hand over control to Fly and queue [asynchronous](http://rowanmanning.com/posts/javascript-for-beginners-async/) operations. Using this syntax we escape [callback hell](http://callbackhell.com/). 

You can yield any value from a generator function. If you `yield` a Promise, _Fly_ is smart enough to [unwrap](https://github.com/domenic/promises-unwrapping#promise-objects) it and reenter the generator after the promise is resolved. _Fly_ is able to do this and more using pseudo-[coroutines](https://en.wikipedia.org/wiki/Coroutine) via [co](https://github.com/tj/co). 


### Screencast

[![asciicast](https://asciinema.org/a/23283.png)](https://asciinema.org/a/23283)



