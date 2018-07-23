# End to End Protractor JS testing

Protractor is an end-to-end test framework for Angular and AngularJS applications. Protractor is a Node.js program built on top of WebDriverJS. Protractor runs tests against your application running in a real browser, interacting with it as a user would.

### Compatibility

Protractor 5 is compatible with nodejs v6 and newer.

Protractor works with AngularJS versions greater than 1.0.6/1.1.4, and is compatible with Angular applications. Note that for Angular apps, the binding and model locators are not supported. We recommend using by.css.

## Quick Start Guide

***

### Setup

1. Visit https://nodejs.org/en/ and download Node js (version 8.xx.x)
2. Install this node js on your machine
3. Open terminal and check installation by typing “node --version”
4. To install protractor, type in terminal: “npm install -g protractor”
5. Again, test protractor installation by: “protractor --version”
6. To set up the Selenium server, type: “webdriver-manager update”

(Note: if any of these commands don’t work you probably need root access, type “sudo” before these commands and try again)

### Running protractor test

1. Start the web server: “webdriver-manager start”
2. Now the Selenium web server is running on: http://localhost:4444/wd/hub
3. In a new terminal, go to the directory where your “conf.js” and “spec.js” files reside.
4. Now run the test by typing: “protractor conf.js”

## Writing the test scripts
Protractor needs two files to run, a spec file and a configuration file.

### Conf.js file

The configuration file lets you change things like which browsers are used and how to connect to the Selenium Server. It also tells where your spec file is. The capabilities object describes the browser to be tested against.
```javascript
exports.config = {
    framework: 'jasmine',
    seleniumAddress: 'http://localhost:4444/wd/hub',
    specs: ['spec.js'],
    multiCapabilities: [{
        browserName: 'firefox'
    }, {
        browserName: 'chrome'
    }]
}
```
### Spec.js

The test scripts are written in this file.
```javascript
describe('Glycan Search testing', function () {
  var website_url = 'http://glycomics.ccrc.uga.edu/ggtest/gui/';

  // browser.waitForAngularEnabled(false);
  browser.ignoreSynchronization = true;
  //------------------------------------------------
  it('should go to Glycan Search page', function () {
    browser.get(website_url);
    //click on the Glycan "explore" button
    element.all(by.css('.gg-card-explore')).first().click();

    expect(browser.getTitle()).toEqual('Glycan Search');
    expect(browser.getCurrentUrl()).toEqual(website_url + 'glycan_search.html');
  });
});
```

The describe() is what we call a suite. This is basically a component of your application; this could be a class or just a slew of functions.
Inside of that you've got the it() function. This is called a spec. It's a JavaScript function that says what some piece of your program should do. For each suite, you can have as many specs as you want to test.
In the it() spec you interact with the page elements and compare the expected and the actual results using the expect() method. More info on how to interact with page elements using various identifiers can be found in the reference documentation links below.


## Running protractor test on Docker-jenkins
[The readme file in this link has info about how to run it on Docker with Jenkins](https://github.com/GW-HIVE/glygen-infrastructure/tree/master/docker-protractor)


## Reference

+ https://www.protractortest.org/#/tutorial
+ https://www.protractortest.org/#/toc
+ https://github.com/angular/protractor/blob/master/docs/faq.md
+ https://github.com/angular/protractor/tree/master/docs