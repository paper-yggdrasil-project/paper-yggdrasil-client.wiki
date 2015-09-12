Redesign `paper-yggdrasil-client`, the client app for Paper Yggdrasil Project.

## Past

I used [`atom-shell`](http://blog.atom.io/2015/04/23/electron.html) and [`Polymer v0.5`](https://www.polymer-project.org/0.5/)

## Current

* [Electron](http://electron.atom.io/)
* [Polymer v1.0](https://www.polymer-project.org/1.0/)
* [ES6](http://yoshiko-pg.github.io/slides/20150425-jsfes/)

### Continue using Polymer ?

* [Riot vs React & Polymer](http://riotjs.com/compare/)

I decided to use Polymer for a while.

### Development Environment

#### for Electron and gulp

* [ぼくのかんがえたさいきょうのElectron](http://qiita.com/Quramy/items/90d61ff37ca1b95a7f6d)
* [Electron の開発環境を gulp + babel で整える](http://qiita.com/nyanchu/items/1dcd42ba6473f6afa575)

#### for Polymer and ES6

* [Guitar Tuner](https://aerotwist.com/blog/guitar-tuner/)

## Future

I'm going to refer to the following repositories:

* [Quramy/electron-jsx-babel-boilerplate](https://github.com/Quramy/electron-jsx-babel-boilerplate)
* [GoogleChrome/guitar-tuner](https://github.com/GoogleChrome/guitar-tuner)

### electron-jsx-babel-boilerplate

#### gulp task

* serve
    * inject:css
    * compile:scripts:watch
    * compile:styles
    * misc
* build
    * html
        * inject:css
    * compile:scripts - using `babel` with {js,jsx} from srcDir to distDir
    * packageJson
    * copy:fonts
    * misc
* package - using `electron-packager` in distDir

### guitar-tuner

#### gulp task

* default
    1. clean
    * bump - using `gulp-bump` with `package.json`
    * getversion - substitute version from `package.json`
    * styles - using `gulp-sass` from srcDir to distDir
    * scripts - buildBundle???
    * root - almost copy
    * html - almost copy
    * images - almost copy
    * third_party - almost copy
    * serviceworker - almost copy
    * watch - watchBundles???
