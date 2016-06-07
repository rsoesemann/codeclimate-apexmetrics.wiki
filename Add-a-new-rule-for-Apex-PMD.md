To implement a new rule you have to understand the structure of [PMD Maven modules](http://pmd.github.io/pmd-5.4.2/customizing/new-language.html). There are four important directories you will working on. `/pmd-apex/src/main/java` contains the important Java classes, like the parser class, the AST node classes and all rule classes. `/pmd-apex/src/main/resources` contains the rulesets, where all rules are defined and specified. `/pmd-apex/src/test/java` contains all unit test classes and `/pmd-apex/src/test/resources` the test cases defined in XML files.

To finally implement you own rule, this are the necessary steps:

1. Create a new java class for the rule, in our example the `AvoidDmlStatementsInLoopsRule.java`class. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreateRuleClass.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreateRuleClass.png)

2. Try to understand similar rules, use them as starting point. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule.png) 

3. Implement your own rule. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule2.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule2.png)

4. Add the definition of the rule to the related ruleset, in our example the category of the rule is performance, so the definition is added to the `performance.xml`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleDefinition.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleDefinition.png)

5. Add the rule to the `ruleset.xml`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToRuleset.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToRuleset.png)

6. Add the rule to the related test class, in our example the `PerformanceRulesTest.java` class. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToTestclass.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToTestclass.png)

7. Create a new xml file with test cases to verify the integrity of your rule. In our example we created the `AvoidDmlStatementsInLoops.xml`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/TestCasesXml.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/TestCasesXml.png)

8. Run the unit tests of the test class you updated in step 5. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunUnitTests.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunUnitTests.png) 

9. If all tests run successfully you are done. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/UnitTestResults.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/UnitTestResults.png)