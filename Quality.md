### Quality
To ensure the best quality we decided to use two approaches:
* BDD - business cases (Behat)
* TDD - unit tests (PHPUnit)

To run unit tests execute:
```
./vendor/bin/phpunit
```

To run BDD tests execute:
```
./vendor/bin/behat
```

Coding styles rules are ensured by several tools:
* Sensio Security Checker
* PHP Static Analysis Tool
* PHP Codesniffer
* PHP Parallel Lint

One command can be used to run all tools above:
```
composer qa-check
```