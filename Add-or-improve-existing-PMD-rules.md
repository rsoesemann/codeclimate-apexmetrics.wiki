If you want to add rules that work similarly to the ones we already have you will have to extend PMD itself.
Those are the steps you need to do:

1. Setup development environment
2. Add a new rule for Apex PMD 
3. Build PMD and test your new rule
4. Commit and Pull Request the new rule

#### Setup development environment

* Install latest Eclipse IDE for Java Developers
* Fork PMD (https://github.com/pmd/pmd) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/Fork.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/Fork.png)
* Connect your eclipse with master branch of your PMD repo [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CloneGitRepo.png) ![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CloneGitRepo2.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CloneGitRepo.png) ![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CloneGitRepo2.png)
* Import the project as general project [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportProject.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportProject.png)
* Delete the project, uncheck the Delete project contents on disk and copy the project location [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/DeleteProject.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/DeleteProject.png)
* Import them as existing Maven Projects and auto-resolve problems [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportExistingMavenProjects.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportExistingMavenProjects.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportMavenProjects.png) ![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportMavenProjects2.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportMavenProjects.png) ![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/ImportMavenProjects2.png)

#### Add a new rule for Apex PMD 

* Create a new rule (example AvoidDmlInLoops) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreateRuleClass.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreateRuleClass.png)
* Use a similar rule as starting point and adapt it [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule2.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/WriteRule2.png)
* Add rule definition to the ruleset of its category and the complete ruleset [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleDefinition.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleDefinition.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToRuleset.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToRuleset.png)
* Add the rule to the according Test class [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToTestclass.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/AddRuleToTestclass.png)
* Create a new xml file with test cases [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/TestCasesXml.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/TestCasesXml.png)
* Run your unit tests [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunUnitTests.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunUnitTests.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/UnitTestResults.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/UnitTestResults.png)

#### Build PMD and test your new rule

* Install Maven (`brew install maven` if you are using Homebrew)
* To build PMD navigate to the root directory of PMD and execute `mvn clean package` [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)
* After building PMD navigate to `/pmd/pmd-dist/target` and unzip `pmd-bin-5.5.0-SNAPSHOT.zip`
* Run PMD `pmd-bin-5.5.0-SNAPSHOT/bin/run.sh pmd -d /files/to/analyse -f text -R apex-ruleset` [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunPMD.png)

#### Commit and Pull Request the new rule

* Synchronize your workspace with your repository [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/SyncWorkspace.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/SyncWorkspace.png)
* Compare and check your changes and commit them [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CompareChanges.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CompareChanges.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/Commit.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/Commit.png)
* Create a pull request [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/NewPullRequest.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/NewPullRequest.png) [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreatePullRequest.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/CreatePullRequest.png)