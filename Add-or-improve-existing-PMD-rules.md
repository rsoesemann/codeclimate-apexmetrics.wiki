If you want to add rules that work similarly to the ones we already have you will have to extend PMD itself.
Those are the steps you need to do:

#### Setup development environment

* Install latest Eclipse IDE for Java Developers
* Fork PMD (https://github.com/pmd/pmd) [fork]
* Connect your eclipse with master branch of your PMD repo [CloneGitRepo1,2]
* Import the project as general project [importproject]
* Delete the project, uncheck the Delete project contents on disk and copy the project location [deleteproject]
* Import them as existing Maven Projects and auto-resolve problems [importexistingmavenproject1,2,3]

#### Add a new rule for Apex PMD 

* Create a new rule (example AvoidDmlInLoops) [CreateRule]
* Use a similar rule as starting point and adapt it [WriteRule]
* Add rule definition to the ruleset of its category and the complete ruleset [ruledefinition/ruleset]
* Add the rule to the according Test class [addruletotestclass]
* Create a new xml file with test cases [testcasesxml]
* Run your tests to [unittests 1,2]

#### Build PMD and test your new rule

* Install Maven (`brew install maven` if you are using Homebrew)
* To build PMD navigate to the root directory of PMD and execute `mvn clean package` [buildpmd]
* After building PMD navigate to `/pmd/pmd-dist/target` and unzip `pmd-bin-5.5.0-SNAPSHOT.zip`
* Run PMD `pmd-bin-5.5.0-SNAPSHOT/bin/run.sh pmd -d /files/to/analyse -f text -R apex-ruleset` [RunPMD]

#### Commit and Pull Request the new rule

* Synchronize your workspace with your repository [syncworkspace]
* Compare and check your changes and commit them [comparechanges,commit]
* Create a pull request [pullrequest1,2]