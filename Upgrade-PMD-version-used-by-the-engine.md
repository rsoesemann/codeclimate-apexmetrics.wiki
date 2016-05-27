Contributions made to PMD will not be automatically used by the Code Climate engine. You have to replace the current build of PMD in the engine with new one. Those are the steps you need to do:

1. Adjust the [pom.xml](https://github.com/Up2Go/pmd/blob/master/pmd-dist/pom.xml) of PMD to get a lean build of PMD only with the required Jars, we recommend you to use our [pom.xml](https://gist.github.com/Up2Go-DavidRenz/071bc46a4cf62ec5a0def4194c13b308).

2. Build PMD. Execute `mvn clean package`in the root directory of PMD.

3. Unzip the generated `pmd-bin-5.5.0-SNAPSHOT.zip` in the `/pmd/pmd-dist/target` directory.

4. Fork the [Apex Metrics engine](https://github.com/Up2Go/codeclimate-apexmetrics).

5. Replace the content of `/codeclimate-apexmetrics/lib/pmd` with the content of your unzipped `pmd-bin-5.5.0-SNAPSHOT` directory.

6. Test and execute your custome engine locally or pull request you changes.