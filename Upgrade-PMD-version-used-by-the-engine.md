Contributions made to PMD will not be automatically used by the Code Climate engine. You have to replace the current build of PMD in the engine with new one. Those are the steps you need to do:

**Build PMD**

1. Adjust the [pom.xml](https://github.com/Up2Go/pmd/blob/master/pmd-dist/pom.xml) of PMD to get a lean build of PMD only with the required Jars, we recommend you to use our [pom.xml](https://gist.github.com/Up2Go-DavidRenz/071bc46a4cf62ec5a0def4194c13b308).

2. [Install Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) (`brew install maven` if you are using [Homebrew](http://brew.sh/)) in order to execute `mvn` commands in your CLI.

3. Before you are able to build PMD you have to create a toolchains.xml file. You can find more information about that in the [official PMD README](https://github.com/pmd/pmd#how-to-build-pmd).

4. To [build PMD](https://github.com/pmd/pmd#how-to-build-pmd) navigate with your CLI to the root directory of PMD and execute `mvn clean package`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)

5. If the build fails you have to have a deeper look into the debug log to find and fix the root cause. Most of the time a test fails or the toolchains.xml file is invalid.



**Update the PMD version of the engine**

1. After your build succeeds navigate to `/pmd/pmd-dist/target` directory. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)

2. Unzip the generated `pmd-bin-*.*.*-SNAPSHOT.zip`.

3. Fork the [Apex Metrics engine](https://github.com/Up2Go/codeclimate-apexmetrics) and connect the repository to your Eclipse and import it as a general project in Eclipse.

4. Replace the content of `/codeclimate-apexmetrics/lib/pmd` with the content of your unzipped `pmd-bin-*.*.*-SNAPSHOT` directory.



**Build and test your custom engine locally**

1. Build and test your custom engine locally. First you need to install [Docker](https://www.docker.com/) and the [Code Climate CLI](https://github.com/codeclimate/codeclimate).

2. Navigate into your `codeclimate-apexmetrics` directory inside your git directory and execute `docker build -codeclimate/codeclimate-apexmetrics` to build your engine. Check if there is a `codeclimate/codeclimate-apexmetrics` image by executing `docker images`.

3. Download the following repositories ([Cumulus](https://github.com/Up2Go/Cumulus), [Milestones-PM](https://github.com/Up2Go/Milestones-PM), [fflib-apex-common](https://github.com/Up2Go/fflib-apex-common), [fflib-apex-mocks](https://github.com/Up2Go/fflib-apex-mocks), [visualforce-table-grid](https://github.com/Up2Go/visualforce-table-grid)) and test your engine by executing `CODECLIMATE_DEBUG=1 codeclimate analyze --dev` inside them. If an error occurs try to understand the root cause and fix it. If the analysis is successful you can go on. 

4. Finally create a Pull Request to merge your changes. You should provide a detailed description of your changes, why you did them and how you tested it. After we checked and merged your pull request we are able to trigger an update on Code Climate to publish your changes.