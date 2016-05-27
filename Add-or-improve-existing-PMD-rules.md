### Add or improve existing PMD rules

If you want to add rules that work similarly to the ones we already have you will have to extend PMD itsself.
Those are the steps you need to do:

#### Setup development environment

* Install latest Eclipse IDE for Java Developers
* Fork PMD (https://github.com/pmd/pmd) [1]
* Connect your eclipse with master branch of your pmd repo [2,3]
* Import the project as general project [4]
* Delete the project, uncheck the Delete project contents on disk and copy the project location [5]
* Import them as existing Maven Projects and auto-resolve problems [6,7,8]

#### Add a new rule for Apex PMD 

* Create a new rule (example AvoidDmlInLoops) [9]
* Use similar rule as starting point and adapt it [10,11]
* Add rule definition to the ruleset of its category and the complete ruleset [12,13]
* Add the rule to the according Test class [14]
* Create a new xml file for the rule with test cases [15]
* Run your tests to [16,17]