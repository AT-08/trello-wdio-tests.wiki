In order to use Data Tables:

In our file.feature

```gherkin
Feature: Title check
  I should be able to go to a website
  and check its title

  Scenario: Get the title of webpage
    Given I go to the website
    Then I expect the title of the page
      | url                   | title  |
      | http://www.google.com | Google |
      | http://www.bing.com   | Bing   |
      | http://trello.com     | Trello |
```

In our file.step.js

```javascript
const { Given, Then } = require('cucumber');
const expect = require('chai').expect;

Given(/^I go to the website$/, () => {});

Then(/^I expect the title of the page$/, (data) => {
  this.values = data.hashes();
  this.values.map(element => {
    browser.url(element.url);
    return expect(browser.getTitle()).to.be.eql(element.title);
  });
});
```