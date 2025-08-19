Using conventional commits is part of coding best practices. They help standardize how we track changes to our repository. They are required to be recognized by semantic versioning and compiling our automatic changelog.

|  R |  Python |    Matlab |
| --------- |:---|:---------|:-----|
| library(tidyverse) |import numpy as np|

| tag | description | what it does |
|---|----|---|---|
| feat | Features | increments version 0.X.0 |
| fix | Bug fix | increments version 0.0.X |
| docs | Documentation | no version change |
| style | Style fix | no version change|
| refactor | Code refactoring | no version change |
| perf | Performance improvements | no version change |
| test | Changes or new tests | no version change|
| build | Builds | no version change |
| ci | Changes/new CI | no version change |
| chore | Other changes | no version change |
| revert | Revert to previous commit | no version change |

For example, a basic commit for a feature may look like this:
git commit -am "feat: New feature added."

This is a great start; however, we want to add details to these commits to further clarify and link them to their area of relevance.
Detailed conventional commits are formatted as: <tag>(<detail>): <Title>

An example of how your detailed commit might look is:
git commit -am "fix(driver): Stanford830 spark_xy property incorrect return type fixed."
Be sure to include a descriptive title since titles are used to the change(s) made in this commit and included in the changelog.

Learn more about conventional commits here:
https://kapeli.com/cheat_sheets/Conventional_Commits.docset/Contents/Resources/Documents/index
and here:
https://www.conventionalcommits.org/en/v1.0.0/#:~:text=BREAKING%20CHANGE%3A%20a%20commit%20that,of%20commits%20of%20any%20type.

To change a past commit's message please follow the documentation for how to do this found here:
https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/changing-a-commit-message
