PMD is a Framework and a [Maven](https://maven.apache.org/) project written in Java and composed of different modules. Beside some general modules like the [pmd-core](https://github.com/pmd/pmd/tree/master/pmd-core) module, there are modules for every supported language, for example [pmd-apex](https://github.com/pmd/pmd/tree/master/pmd-apex). This modules vary in complexity. Some of them just offer a simple Copy/Paste Detector (CPD), like [pmd-perl](https://github.com/pmd/pmd/tree/master/pmd-perl). Others provide complete language-specific static code analysis tools, like [pmd-apex](https://github.com/pmd/pmd/tree/master/pmd-apex).

This [language modules of PMD](https://pmd.github.io/pmd-5.4.1/customizing/new-language.html) are all structured in the same way. 
A Parser parses the source code into an [abstract syntax tree (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree), every generated node has to be represented as a Java class. The Apex-module implements the Apex parser used by the [Force.com IDE](https://github.com/forcedotcom/idecore/issues/167) to parse source code to ASTs. Based on this ASTs and their nodes it is possible to apply rules. 

The [AvoidDeeplyNestedIfStatements rule](https://github.com/Up2Go/pmd/blob/master/pmd-apex/src/main/java/net/sourceforge/pmd/lang/apex/rule/complexity/AvoidDeeplyNestedIfStmtsRule.java) for example checks if there are if-statement nodes with more than one if-statement node above them in the tree. If that is true the rule adds a violation. Currently the Apex-module of PMD offers a few Apex-specific rules, like the [AvoidSoqlInLoops rule](http://pmd.sourceforge.net/snapshot/pmd-apex/rules/apex/performance.html#AvoidSoqlInLoops) and [Java rules](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html), we liked in general and we were able to port with the information the Apex-parser provides. 

If you want to add rules that work similarly to the ones we already have you will have to extend PMD itself.

Those are the steps you need to do:

1. [Setup development environment](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/setup-development-environment)

2. [Add a new rule for Apex PMD](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/add-a-new-rule-for-apex-pmd)

3. [Build PMD and test your new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/build-pmd-and-test-your-new-rule)

4. [Commit and Pull Request the new rule](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Commit-and-Pull-Request-the-new-rule)

#### Get to know available AST nodes

To understand which AST nodes are recognized by the Parser and can be visited in your rules the PMD RuleDesigner is very helpful as it allows you to paste an Apex class or trigger into a box and see the recognized nodes with some of their attributes. 

More details about the Rule Designer can be found in the [PMD documentation section "How to write a PMD rule"](http://pmd.sourceforge.net/pmd-4.3/howtowritearule.html).