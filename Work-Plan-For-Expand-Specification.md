This page contains a technical analysis for the functionality requested in [Expanded Lending Pool Bounty Specification](https://github.com/Agoric/agoric-sdk/issues/6406). The work is split into packages.

Every package contains a list of `Requirements`, a `Review of The Important Problems`, a `Time Estimation`, an `Estimated Effort Point`  and a list of `Risk Factors`.

> `Estimated Effort Point` tries to estimate the effort for the package and the total effort for all packages is equal to 100 points.

### Package-1
***
> I assume the phrase `Collateral onboarding controlled by governance` in the bounty specification is the equivalent of adding a new pool to our protocol. 

Adding a new pool should be controlled by governance voting. The requirements for this functionality is as follows;
* The votes need to be counted in a weighted manner.
* The number of voters should be determined dynamically as only token holders with a certain amount or higher will be allowed to vote.
* The ability to pose a new question should be handled dynamically as only token holders with a certain amount or higher will be allowed to vote. 
* The `apiGovernance` feature of the governance package should be used.

In order to match above requirements, a new electorate contract should be implemented as there is no contract that currently has the abilities for requirement number two and three. Since we're going to implement and use a new component on top of the existing `governance` package, there needs to be a validation from the Agoric engineering team, namely Chris Hibbert as he mostly implemented `governance` package.


#### Time Estimation
8 working days, 8 x 8 = 64 working hours.

#### Estimated Effort Point
30 Points

#### Risk Factors
* Adding a new component on top of existing `governance` package.
     1. Technical problems during implementation.
     2. Agreeing on a product behavior or a security trade-off with Agoric engineering team.
     3. Getting the new governance component validated by Agoric engineering team.
     > The risk factors number two and three are dangerous and can lead to delays that are more than a few days because finding a time slot that works for both parties or getting the Agoric team take a look at the problem that blocks us can sometimes take while.
* Currently there's no sample usage of `apiGovernance` feature as I can find. If there's a bug or a problem related to this we might need re-design or get blocked all together.

### Package-2
***
__*Work In Progress*__

