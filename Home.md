## Goals

The guiding goals of developing the Sauce gem are:

 * To make it *trivial* to run **many** test cases in parallel on top of Sauce
 * To allow for seamless integration with Sauce, in both directions. A test case should never be "locked" to Sauce, running Selenium locally should always be feasible.
 * To require as little setup or configuration as possible

## Components

The Sauce ruby gem, as of 2.1, is split into different "peripheral" gems to accommodate different styles of testing.

Currently this includes:

 * **sauce.gem** - The core gem, includes basic dependencies such as [selenium-webdriver](http://rubygems.org/gems/selenium-webdriver) and [capybara](http://rubygems.org/gems/capybara).
 * **sauce-cucumber.gem** ([documentation](wiki/Cucumber-and-Capybara)) - Gem for adding [Cucumber](https://github.com/cucumber/cucumber) [Hooks](https://github.com/cucumber/cucumber/wiki/Hooks) to make writing Sauce-powered scenarios easier.
 * **sauce-jasmine.gem** ([documentation](wiki/Jasmine)) - Gem built around the [Jasmine gem](https://github.com/pivotal/jasmine-gem) to support running [Jasmine](https://github.com/pivotal/jasmine) JavaScript tests.

## Configuration
Check out the (in)Complete guide to configuration (Here)[https://github.com/sauce-labs/sauce_ruby/wiki/Configuration----The-(in)Complete-Guide].  It includes full details of every configuration option and how to customise the environment before your tests run.

## Run tests in parallel
The Gem includes builtin support for running your tests in parallel using Cucumber & Capybara, or RSpec.  Check out the [Parallelisation Guide](https://github.com/sauce-labs/sauce_ruby/wiki/Concurrent-Testing).

## Frequently Asked Questions

See the [FAQ](wiki/FAQ)

## Using Cucumber with Sauce Labs

The [Cucumber and Capybara](wiki/Cucumber-and-Capybara) goes into detail on writing effective scenarios in Cucumber, and running those scenarios on Sauce Labs with Capybara and the Sauce gem.