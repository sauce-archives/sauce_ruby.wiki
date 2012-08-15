## Components

The Sauce ruby gem, as of 2.1, is split into different "peripheral" gems to accommodate different styles of testing.

Currently this includes:

 * **sauce.gem** - The core gem, includes basic dependencies such as [selenium-webdriver](http://rubygems.org/gems/selenium-webdriver) and [capybara](http://rubygems.org/gems/capybara).
 * **sauce-cucumber.gem** ([documentation](wiki/Cucumber-and-Capybara)) - Gem for adding [Cucumber](https://github.com/cucumber/cucumber) [Hooks](https://github.com/cucumber/cucumber/wiki/Hooks) to make writing Sauce-powered scenarios easier.
 * **sauce-jasmine.gem** ([documentation](wiki/Jasmine)) - Gem built around the [Jasmine gem](https://github.com/pivotal/jasmine-gem) to support running [Jasmine](https://github.com/pivotal/jasmine) JavaScript tests.

## Frequently Asked Questions

See the [FAQ](FAQ)

## Using Cucumber with Sauce Labs

The [Cucumber and Capybara](wiki/Cucumber-and-Capybara) goes into detail on writing effective scenarios in Cucumber, and running those scenarios on Sauce Labs with Capybara and the Sauce gem.