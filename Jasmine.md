The `sauce-jasmine` gem provides some hooks for running [Jasmine](https://github.com/pivotal/jasmine) JavaScript tests on top of Sauce.

This requires the [Jasmine gem](https://github.com/pivotal/jasmine-gem) in order to operate.

The `sauce-jasmine` gem provides a few helpful Rake tasks:

```
-> % rake -T sauce
rake jasmine:sauce           # Execute Jasmine tests in a Chrome browser on Sauce
rake jasmine:sauce:all       # Execute Jasmine tests in Chrome, Firefox and Internet Explorer on Sauce
rake jasmine:sauce:chrome    # Execute Jasmine tests in chrome
rake jasmine:sauce:firefox   # Execute Jasmine tests in firefox
rake jasmine:sauce:iexplore  # Execute Jasmine tests in iexplore
-> %
```
