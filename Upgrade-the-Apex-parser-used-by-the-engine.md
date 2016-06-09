As mentioned at the [Add or improve existing PMD rules](https://github.com/Up2Go/codeclimate-apexmetrics/wiki/Add-or-improve-existing-PMD-rules) page [we are using](https://github.com/pmd/pmd/tree/master/pmd-apex/repo/apex) the parser of the [Force.com IDE](https://github.com/forcedotcom/idecore) to parse Apex source code into [abstract syntax trees](https://en.wikipedia.org/wiki/Abstract_syntax_tree). This Jars are currently snapshots and closed source but we are allowed to use them as they might become real open source some day. You can find more information about that [here](https://github.com/forcedotcom/idecore/issues/167). 

There always can be a new snapshot of the parser, where they add new nodes or change the definition of current ones. [Nick Chen](http://www.vazexqi.com/), a software developer at Salesforce.com responsible for the Force.com IDE, [explained how to check the internals of the jars](https://github.com/forcedotcom/idecore/issues/167#issuecomment-195508936). If something changes we need to update the parser and adapt PMD. 

To update the Apex parser used by the engine this are the steps to do:

> TODO: list the steps