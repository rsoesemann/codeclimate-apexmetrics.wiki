## How To Contribute

There is a lot of room for improvement or extension. Depending on what you want to do you eighter need to fork, extend and pull request [this repository](https://github.com/Up2Go/codeclimate-apexmetrics) or the [PMD repository](https://github.com/pmd/pmd).

### [Add or improve existing PMD rules](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Add-or-improve-existing-PMD-rules)
If you want to add rules that work similarly to the [ones we already have you will have](https://github.com/Up2Go/codeclimate-apexmetrics#what-issues-are-currently-recognized) you have to extend PMD itself.

### [Upgrade PMD version used by the engine](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Upgrade-PMD-version-used-by-the-engine)
Contributions made to [PMD](https://github.com/pmd/pmd) will not be automatically used by this [Code Climate engine](https://github.com/Up2Go/codeclimate-apexmetrics). You have to replace the current build of PMD in the engine with a new one.

### [Upgrade the Apex parser used by the engine](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Upgrade-the-Apex-parser-used-by-the-engine)
[We are using](https://github.com/pmd/pmd/tree/master/pmd-apex/repo/apex) the parser of the [Force.com IDE](https://github.com/forcedotcom/idecore) to parse Apex source code into [abstract syntax trees](https://en.wikipedia.org/wiki/Abstract_syntax_tree). This Jars are currently snapshots and we need to update them if they release new snapshots.

### [Add new engine component](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Add-new-engine-component)
Beside extending the underlying PMD framework people could also add totally new mechanisms to evaluate code. Code would then not only run through PMD but also through other internal components. Ideas for such an extension are:
* Using the Tooling Api and then reporting back on usused code across class boundaries as [implemented by Salesforce.com MVP Andrew Fawcett](https://andyinthecloud.com/2013/02/02/spring-cleaning-apex-code-with-the-tooling-api/)
* Integrate PMD CPD (=Copy Paste Detector) into engine (see https://github.com/Up2Go/codeclimate-apexmetrics/issues/29)