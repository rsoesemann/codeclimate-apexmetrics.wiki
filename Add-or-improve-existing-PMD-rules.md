PMD is a [Maven](https://maven.apache.org/) project and composed of different modules. Beside some general modules like the [pmd-core](https://github.com/pmd/pmd/tree/master/pmd-core) module, there are modules for every supported language, for example [pmd-apex](https://github.com/pmd/pmd/tree/master/pmd-apex). This modules vary in complexity. Some of them just offer a simple Copy/Paste Detector (CPD), like [pmd-perl](https://github.com/pmd/pmd/tree/master/pmd-perl). Others provide complete language-specific static code analysis tools. 

This tools are parsing source code into [abstract syntax trees (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree) and allow to apply rules to them.

If you want to add rules that work similarly to the ones we already have you will have to extend PMD itself.
Those are the steps you need to do:

1. [Setup development environment](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/setup-development-environment)

2. [Add a new rule for Apex PMD](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/add-a-new-rule-for-apex-pmd)

3. [Build PMD and test your new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/build-pmd-and-test-your-new-rule)

4. [Commit and Pull Request the new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Commit-and-Pull-Request-the-new-rule)