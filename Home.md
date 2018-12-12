# Trello WebDriverIO / Cucumber testing

***
## First steps
Before you need to install some apps:

* Java jdk 8 at least.
* NodeJS 8 al least, last stable version is recommend.
* Git last stable version is recommend.

We proceed to create new project:

```javascript
$ npm init
$ npm i --save webdriverio@latest
$ wdio config
```

We need to install and to create some dependencies:

```javascript
$ npm i --save chai@latest 
$ npm i --save selenium-standalone@latest
$ npm i --save wdio-selenium-standalone-service@latest
$ npm i --save wdio-cucumber-framework@latest
$ npm i --save wdio-spec-reporter@latest
```
Finally, used npm to install some global app:

```javascript
$ npm i --g selenium-standalone@latest
$ npm i --g wdio-selenium-standalone-service@latest
$ npm i --g wdio-cucumber-framework@latest
```