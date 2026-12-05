# Silverstripe Fulltext Search Engine SUPER Simple
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-fulltext-search-engine-simple.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-fulltext-search-engine-simple)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-fulltext-search-engine-simple/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-fulltext-search-engine-simple/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-fulltext-search-engine-simple/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-fulltext-search-engine-simple?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/fulltext-search-engine-simple/version)](https://packagist.org/packages/sunnysideup/fulltext-search-engine-simple)
[![License](https://poser.pugx.org/sunnysideup/fulltext-search-engine-simple/license)](https://packagist.org/packages/sunnysideup/fulltext-search-engine-simple)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/fulltext-search-engine-simple/d/monthly)](https://packagist.org/packages/sunnysideup/fulltext-search-engine-simple)


## TL;DR

How to get a list of 1000 results...
```php
$list = Sunnysideup\FullTextSearchEngineSimple\Api\Engine::get_matches(
    'Keywords go here',
    [SiteTree::class, File::class],
    0,
    1000
);
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/fulltext-search-engine-simple
```

### Configuration



In the `_config` folder you will find the `fulltext-search-engine-simple.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `fulltext-search-engine-simple.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
