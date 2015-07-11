## _Fly_ Quickstart
> Duration (< 5 min)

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

4. Let's create the simplest task. Copy a file to a backup directory:

```
$EDITOR Flyfile.babel.js
```

> > Flyfiles can be written in ES5/[6](/examples/Flyfile.babel.js)/[7](/examples/Flyfile7.babel.js) and [other](https://github.com/jashkenas/coffeescript/wiki/List-of-languages-that-compile-to-JS) variants.

ES5
```
exports.default = function* () {
  yield this
    .source("secret")
    .target("backup")
}
```
ES6
```js
export default function* () {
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
[23:51:52] Flying with /Users/$USER/.../try_fly/Flyfile.babel.js...
[23:51:52] Starting "default"
[23:51:52] Finished "default" in 14 ms
```

8. Confirm the filed was copied to the backup directory:
 
```
cat backup/secret
42
```

9. That's it. Now, head on to the [documentation] / [wiki] to learn how to write Flyfiles.


### Screencast

[![asciicast](https://asciinema.org/a/6xfw5dihbe9zlj23y8da9w1tf.png)](https://asciinema.org/a/6xfw5dihbe9zlj23y8da9w1tf)