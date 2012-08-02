### There's JSON in my Cucumber!

In some situations you, a frustrating dependency issue can result in JSON getting exposed up into your Cucumber steps. This usually can be solved by updating multi_json, as per this [Stack Overflow article](http://stackoverflow.com/questions/10334071/capybara-selenium-rspec-loaderror-when-setting-js-to-true)

### My Ruby server isn't getting forwarded via Sauce Connect

The list of automatically forwarded ports for "localhost" on Sauce VMs can be [found in this document](http://saucelabs.com/docs/sauce-connect#localhost)