Here's a list of 3rd-party tools and resources that I either use or is interested in.

This is similar to [awesome lists](https://github.com/sindresorhus/awesome), but I don't want to call this that. Awesome lists are glorified reinventions of social bookmarking with a fancy marketing name.

# 🔨 JavaScript Tools

## 📦 Bundlers

Things I need:

* ES6 Modules support

Things I don't need:

* Bundling HTML/CSS (maybe, but they're better left to component frameworks)
* Transpiling: Since I'm building a Chrome/Firefox extension, there's no need to support old browsers.

I have no intention of adding a bundler *now*, but just in case:

* [Rollup](https://rollupjs.org) seems promising. No config, ES6 Modules support out of the box. # of install dependencies are small.
    * **Install size: 4MB**
* [Browserify](http://browserify.org/) requires [esmify](https://github.com/mattdesl/esmify) to work with ES6 Modules. Install size of Browserify + esmify.
    * **Install size: 23MB** with esmify
* [Webpack](https://webpack.js.org) is notorious for being hard to configure--which needs more investigation.
    * **Install size: 26MB**
* [Parcel](https://parceljs.org/): Too big!
    * **Install size: 97MB**

## 👷 Test Frameworks

Things I need:

* Snapshot Testing
* Should be able to test ES6 Modules (not a big problem since we have [esm](https://github.com/standard-things/esm))

List of potential frameworks:

* [AVA](https://github.com/avajs/ava): Smaller than Jest. It's built by [Sindre Sorhus](https://sindresorhus.com/), who is a strong advocate of micro-packages in the JavaScript ecosystem--which I personally disagree with.
    * **Install size: 27MB**
* [Jest](https://jestjs.io): Lots of good features. Very big, though.
    * **Install size: 47MB**
* [Mocha](https://mochajs.org/): The one I'm using now. Pretty decent and lightweight. It's just a test runner, though, and requires a separate snapshot testing package, such as [snap-shot-it](https://github.com/bahmutov/snap-shot-it).
    * **Install size: 11MB** or 16MB with snap-shot-it

Note: It appears that using **esm** breaks code coverage tools like [Istanbul](https://istanbul.js.org/).

# 🌐 Websites

* [Best of JS](https://bestofjs.org/): Good for comparing JS products.