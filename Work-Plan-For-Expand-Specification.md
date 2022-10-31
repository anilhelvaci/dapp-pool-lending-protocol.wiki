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
* The governed api should control the `addNewPoolType` method.

In order to match above requirements, a new electorate contract should be implemented as there is no contract that currently has the abilities for requirement number two and three. Since we're going to implement and use a new component on top of the existing `governance` package, there needs to be a validation from the Agoric engineering team, namely Chris Hibbert as he mostly implemented `governance` package.


#### Time Estimation
10 working days, 10 x 8 = 80 working hours.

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

Implement the risk controls listed in the bounty specification other than the first one since it is done in the first package;
* Below risk controls should be variables in the `ParamManager` of specific pools;
     1. Individual assets can be marked borrowable or non-borrowable
     2. Individual assets can be marked usable as collateral or not
     3. Limit can be set on supply accepted per collateral
* (!Optional) Manage the above risk controls via governance voting.
     > Discuss this with Agoric team, let them it will take some additional time to implement this.

#### Time Estimation
5 working days, 5 x 8 = 40 working hours.

3 additioal working days, 3 x 8 = 24 working hours, if Agoric team wants governance voting for the risk controls.

#### Estimated Effort Point
15 Points if no governance voting, 24 points if governance voting implemented.

#### Risk Factors
* The risk control: `Limit can be set on supply accepted per collateral` is not very clear right now, I did my estimations assuming it's something like `Minimum collateral accepted per loan`. If there's more to it, this might mean a more complex logic which will expand the implementation process. But I consider this as a <ins>low risk</ins>.

### Package-3
***





