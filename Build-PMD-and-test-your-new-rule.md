1. [Install Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) (`brew install maven` if you are using [Homebrew](http://brew.sh/)) in order to execute `mvn` commands in your CLI.

2. Before you are able to build PMD you have to create a toolchains.xml file. You can find more information about that in the [official PMD README](https://github.com/pmd/pmd#how-to-build-pmd).

3. To [build PMD](https://github.com/pmd/pmd#how-to-build-pmd) navigate with your CLI to the root directory of PMD and execute `mvn clean package`. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildPMD.png)

4. If the build fails you have to have a deeper look into the debug log to find and fix the root cause. Most of the time a test fails or the toolchains.xml file is invalid.

5. After your build succeeds navigate to `/pmd/pmd-dist/target` directory. [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/BuildSuccess.png)

6. Unzip the generated `pmd-bin-*.*.*-SNAPSHOT.zip`.

7. Run PMD `pmd-bin-*.*.*-SNAPSHOT/bin/run.sh pmd -d /files/to/analyse -f text -R apex-ruleset`. More information about running PMD via command line you can finde [here](http://pmd.sourceforge.net/snapshot/usage/running.html). [![](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunPMD.png)](https://raw.githubusercontent.com/Up2Go/codeclimate-apexmetrics/master/resources/wiki/RunPMD.png)