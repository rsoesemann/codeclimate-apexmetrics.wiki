> TODO: Don't forget how we suffered working with the Terminal and CLI the first time. Show how good output looks, how a clean build looks like and how to cope with the CLI.

Contributions made to PMD will not be automatically used by the Code Climate engine. You have to replace the current build of PMD in the engine with new one. Those are the steps you need to do:

1. Adjust the [pom.xml](https://github.com/Up2Go/pmd/blob/master/pmd-dist/pom.xml) of PMD to get a lean build of PMD only with the required Jars, we recommend you to use our [pom.xml](https://gist.github.com/Up2Go-DavidRenz/071bc46a4cf62ec5a0def4194c13b308).

2. [Install Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) (`brew install maven` if you are using [Homebrew](http://brew.sh/)) in order to execute `mvn` commands in your CLI.

3. To [build PMD](https://github.com/pmd/pmd#how-to-build-pmd) navigate with your CLI to the root directory of PMD and execute `mvn clean package`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)

4. Unzip the generated `pmd-bin-5.5.0-SNAPSHOT.zip` in the `/pmd/pmd-dist/target` directory.

> TODO: Is it really correct that we have 5.5.0 in there. What if PMD is on 5.9?

5. Fork the [Apex Metrics engine](https://github.com/Up2Go/codeclimate-apexmetrics).

6. Replace the content of `/codeclimate-apexmetrics/lib/pmd` with the content of your unzipped `pmd-bin-5.5.0-SNAPSHOT` directory.

> TODO: How should they test and what should they test for. Why "or pull request". If they want it live on Code Climate they need to pull request. Only we can trigger a CC update. Tell then to explain in detail in their pull request what they did where and why and how they tested it. Without confidence I would not accept any pull request.

7. Test and execute your custome engine locally or pull request you changes.