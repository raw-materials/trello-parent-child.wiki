## Preparation

```bash
# Install gulp globally (if you don't have it yet)
$ sudo npm install -g gulp

# Install dependencies
$ npm install
```

## Application Structure

![application structure](https://s3.amazonaws.com/f.cl.ly/items/0T0L3z343m3S092u2G3A/Image%202015-12-16%20at%206.17.49%20PM.png?v=c8a1bdb5 "application structure")

## Build & Run

You need use gulp for building the source extension packages for all browsers:
​
```bash
$ gulp
```
​After execution of the command unpacked extensions for all target browsers will be located in `build` directory. Name, version, description and homepage url of extension set automatically based on file `package.json`.

Run extension in Firefox:
```bash
$ gulp run
```

## Release and Publishing
​
Compile release versions for all supported browsers:
​
```bash
$ gulp dist
```
​
Packed and signed extensions will be located in `dist` directory.

**Warning:** to build of ready extension package for Safari we need add certificate files to directory `/vendor/safari/certs/`.
​
For more information read: [Building a Safari Extension](https://github.com/robertknight/xar-js#building-a-safari-extension).
