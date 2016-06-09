Contributions made to PMD will not be automatically used by the Code Climate engine. You have to replace the current build of PMD in the engine with new one. Those are the steps you need to do:

1. Adjust the [pom.xml](https://github.com/Up2Go/pmd/blob/master/pmd-dist/pom.xml) of PMD to get a lean build of PMD only with the required Jars, we recommend you to use our [pom.xml](https://gist.github.com/Up2Go-DavidRenz/071bc46a4cf62ec5a0def4194c13b308).

2. [Install Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) (`brew install maven` if you are using [Homebrew](http://brew.sh/)) in order to execute `mvn` commands in your CLI.

3. To [build PMD](https://github.com/pmd/pmd#how-to-build-pmd) navigate with your CLI to the root directory of PMD and execute `mvn clean package`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)

4. After your build succeeds navigate to `/pmd/pmd-dist/target` directory. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)

5. Unzip the generated `pmd-bin-*.*.*-SNAPSHOT.zip`.

6. Fork the [Apex Metrics engine](https://github.com/Up2Go/codeclimate-apexmetrics).

7. Replace the content of `/codeclimate-apexmetrics/lib/pmd` with the content of your unzipped `pmd-bin-*.*.*-SNAPSHOT` directory.

8. Test and execute your custom engine locally and pull request you changes. You should provide a detailed description of your changes, why you did them and how you tested it. After we checked and merged your pull request we are able to trigger an update on Code Climate to publish your changes.