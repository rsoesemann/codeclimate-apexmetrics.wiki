> TODO: Introduce PMD so people understand its a framework written in Java that parses code to an AST and analyses its nodes. Tell them that we are using a parser used by the Force IDE (reference all our discussions). Tell then that the parser and or Apex has a few differences to regular parsers. Tell them that we ported Java rules that a) we liked in general b) were easily portable with the nodes we understood and c) were the required info exists in the AST. Name a few Java rules that weren't portable at all and say why.

PMD is a [Maven](https://maven.apache.org/) project and composed of different modules. Beside some general modules like the [pmd-core](https://github.com/pmd/pmd/tree/master/pmd-core) module, there are modules for every supported language, for example [pmd-apex](https://github.com/pmd/pmd/tree/master/pmd-apex). This modules vary in complexity. Some of them just offer a simple Copy/Paste Detector (CPD), like [pmd-perl](https://github.com/pmd/pmd/tree/master/pmd-perl). Others provide complete language-specific static code analysis tools, like [pmd-apex](https://github.com/pmd/pmd/tree/master/pmd-apex).

This modules are all designed the same. A Parser parses the source code into a [abstract syntax tree (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree), every generated node have to be represented as a Java class. Based on this ASTs and their nodes it is possible to apply rules. 
The [Avoid-deeply-nested-if-statements rule](https://github.com/Up2Go/pmd/blob/master/pmd-apex/src/main/java/net/sourceforge/pmd/lang/apex/rule/complexity/AvoidDeeplyNestedIfStmtsRule.java) for example checks if there are if-statement nodes with more than one if-statement node above them in the tree. If that is true the rule adds a violation.

If you want to add rules that work similarly to the ones we already have you will have to extend PMD itself.
Those are the steps you need to do:

1. [Setup development environment](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/setup-development-environment)

2. [Add a new rule for Apex PMD](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/add-a-new-rule-for-apex-pmd)

3. [Build PMD and test your new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/build-pmd-and-test-your-new-rule)

4. [Commit and Pull Request the new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Commit-and-Pull-Request-the-new-rule)