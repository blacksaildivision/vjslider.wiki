# Changelog moved

Change log for version 2.*.* of the slider can be found in repo file: [CHANGELOG.md](https://github.com/blacksaildivision/vjslider/blob/master/CHANGELOG.md)
***


## 1.1.1
* Add support for `passive` option in `addEventListener` 
* Update all dependencies to latest versions 

## 1.1.0
* Add new option `waitForAnimationEnd`. By default it’s set to `true`. When this option is enabled `next()` and `prev()` methods will wait until the slide animation will end
* Update all dependencies to latest versions 

## 1.0.11
* Update all dependencies to latest versions

## 1.0.10
* Update all dependencies to latest versions

## 1.0.9
* Update all libraries to latest version to avoid `flatmap-stream` package critical vulnerability

## 1.0.8
* Update all libraries to latest version to avoid all possible vulnerabilities

## 1.0.7
* Add touch support for mobile devices and mouse swipes as a desktop fallback
* Fix bug when parent container has display: none or was positioned outside of the screen
* Migrate to Webpack 4
* Replace CasperJS with Jest and Puppeteer
* Update packages to latest versions

## 1.0.6
* Add slides cloning when number of slides < number of visible slides. No exception thrown.
* Update all packages to latest versions
* Change demo pages to use single JS file instead of separate script embedded in each file

## 1.0.5
* Fix bug with exception (invalid order of parsing passed settings)
* Remove unused `gulpfile.js`

## 1.0.4
* Fix bug with empty space in slider when element was not visible, (ie. `display: none;`)
* Gulp and all gulp plugins removed from dependencies in favor of running casperjs tests from npm command `npm test`
* Update missing documentation on some functions
* Update all packages to latest versions
* Add `destroy()` method that can revert HTML to original version and remove slider
* Remove `oTransitionEnd` event
* Add `reload()` method with possibility to alter options 
* Add tests for new functionalities and remove linter warnings from test files
 
## 1.0.3
* Add possibility of displaying more than 1 slide in slider viewport
* Migrate Sass/Autoprefixer from Gulp To WebPack
* Fix issue with Object.assign()

## 1.0.2
* Vertical centering for slides added
* Migrate local server from Gulp to WebPack
* Update Babel and Babel es2015 preset to latest versions

## 1.0.1
* Migrate JS part from Gulp to WebPack
* Add `module.export` and export vjslider class for in-browser usage
* Update all packages to latest versions 