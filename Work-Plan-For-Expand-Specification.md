This page contains a technical analysis for the functionality requested in [Expanded Lending Pool Bounty Specification](https://github.com/Agoric/agoric-sdk/issues/6406). The work is split into packages.

Every package contains a list of `Requirements`, a `Review of The Important Problems`, a `Time Estimation`, an `Estimated Effort Point`  and a list of `Risk Factors`.

> `Estimated Effort Point` tries to estimate the effort for the package in terms of engineering and technical challenges over a scale of 100.

### Package-1
***
> Agoric team confirmed us on this assumption: *I assume the phrase `Collateral onboarding controlled by governance` in the bounty specification is the equivalent of adding a new pool to our protocol.*

Adding a new pool should be controlled by governance voting. The requirements for this functionality is as follows;
* The votes need to be counted in a weighted manner.
* Anyone who has at least 1 GOV token can vote.
* The ability to pose a new question should be handled dynamically as only token holders with a certain amount or higher will be allowed to vote. 
* The `apiGovernance` feature of the governance package should be used.
* The governed api should control the `addNewPoolType` method.

In order to match above requirements, new `Electorate` and `ElectionManager` contracts should be implemented as there is no contracts that currently has the abilities for requirement number two and three. Since we're going to implement and use new components on top of the existing `governance` package, there needs to be a validation from the Agoric engineering team, namely Chris Hibbert as he mostly implemented `governance` package.


#### Time Estimation
13 working days, 13 x 8 = 104 working hours.

#### Estimated Effort Point
50 Points

#### Risk Factors
* Adding a new component on top of existing `governance` package.
     1. Technical problems during implementation.
     2. Agreeing on a product behavior or a security trade-off with Agoric engineering team.
     3. Getting the new governance component validated by Agoric engineering team.
     > The risk factors number two and three are dangerous and can lead to delays that are more than a few days because finding a time slot that works for both parties or getting the Agoric team take a look at the problem that blocks us can sometimes take while.
* Currently there's no sample usage of `apiGovernance` feature as I can find. If there's a bug or a problem related to this we might need a re-design or get blocked all together.
* [In this office hours session](https://github.com/Agoric/documentation/issues/576#issuecomment-1309147889) we've been advised to use `attestations` instead of locking tokens to vote on questions. Since `attestations` are kind of a black-box to me now, I see this as a risk.
> __Risk Factor - I:__ In the meeting with Agoric team, we've been told that our work on new governance components will be prioritized so we >don't expect a huge risk one getting the code reviewed from Agoric Engineering Team.<br>
>__Risk Factor - II:__ Dan Connolly showed us the test related to this clause. We don't expect any problems on this.

### Package-2
***

Implement the risk controls listed in the bounty specification other than the first one since it is done in the first package;
> We might consider not use `ParamManager` for theses ones since we won't be implementing a governance mechanism for these.<br>
* Below risk controls should be variables in the `ParamManager` of specific pools;
     1. Individual assets can be marked borrowable or non-borrowable
     2. Individual assets can be marked usable as collateral or not
     3. Limit can be set on supply accepted per collateral
> (!Optional) Manage the above risk controls via governance voting.
> * After discussion with Agoric team, we've <ins>decided to let this one go.</ins>

#### Time Estimation
7 working days, 7 x 8 = 56 working hours.

#### Estimated Effort Point
30 Points if no governance voting

#### Risk Factors
* The risk control: `Limit can be set on supply accepted per collateral` is not very clear right now, I did my estimations assuming it's something like `Minimum collateral accepted per loan`. If there's more to it, this might mean a more complex logic which will expand the implementation process. But I consider this as a <ins>low risk</ins>.
     * Important!!! After the meeting with Agoric team, we now have a clear description of the intended behavior. This is no more a <ins>risk factor.</ins>

### Package-3
***

Introduce a governance token;
* Mint X amounts of GOV tokens on startup. This will be the whole supply for the GOV token.
* The X amount should be accepted through the terms.
* The GOV token should be distributed to a specific set of users in order to demonstrate the token weighted voting capability.

#### Time Estimation
1 working day, 1 x 8 = 8 Hours

#### Estimated Effort Point
10 Effort Points.

#### Risk Factors
* This package does not contain a foreseeable risk factor as of now.

### Demonstration
***

Should demonstrate the behaviors below,
* The whole supply of GOV tokens should be minted on contract startup.
* Special users should be able to get their GOV tokens.
* A user with insufficient balance to make a proposal tries to pose a question and fails.
* A user with sufficient balance to make a proposal tries to pose a question and voting begins.
* Voting completes with `For` and a new pool is added.
* After the new pool is added some arbitrary user deposits money to the pool.
* Once there's liquidity in the pool, a user borrows from the new pool by putting some `protocolToken` as collateral where the collateral amount is just under the allowed limit for that `protocolToken`.
* Some other user tries to borrow using the same `protocolToken` as collateral but they fail because the total amount of `protocolToken` used as collateral will be over the limit if the user's borrow request succeeds.
* The user that holds the new pool's protocolToken borrows from some other pool.
* The creator marks the new pool's protocolToken as not-usable as collateral.
* Some other user tries to borrow using the new pool's protocolToken and fails.
* The creator marks the new pool's underlyingAsset as non-borrowable.
* A user tries to borrow from the newly added pool using a different protocolToken as collateral but fails because the underlyingAsset of the newly added pool is now marked as non-borrowable.

#### Time Estimation
4 working day, 4 x 8 = 32 Hours

#### Estimated Effort Point
30 Effort Points.

#### Risk Factors
* If there's a request to update the `agoric-sdk` version before the demonstration, the time it takes to update the `agoric-sdk` version should be <ins>added</ins> to the `Time Estimation` above.


### (Deprecated) Package-3
***

> Important!!! This package is __DEPRECATED__ as a result of the meeting we've had with Agoric team.

Introduce a governance token;
* Mint X amounts of governance token on startup.
* Clarify the questions below about the phrase `X amount of governance tokens should be controlled by the creator until they are transferred.`,
     1. What are the exact behaviors meant by `controlling governance tokens` ?
     2. Where does the creator `transfer` those tokens?
     3. What's the relation between the governance tokens minted on startup and the reserve contract?
* What is preferred way to distribute these governance tokens to the users?
* What will the protocol do when it distributes all tokens minted on creation?

#### Time Estimation
Can't give a time estimation until further clarification on topics listed in requirements.

#### Estimated Effort Point
Can't estimate an effort point until further clarification on topics listed in requirements.

#### Risk Factors
* We should clarify the behaviors expected from governance token.

### (Canceled) Package-4
***

> Important!!! This package is __CANCELED__ as a result of the meeting we've had with Agoric team.

>Economics: <br>
>Protocol earnings (borrow interest rate - supply interest rate) accrue to a contract reserve address and to an address that distributes to governance token holders in a parameterized ratio
>Governance may vote to change the ratio

* In Compound Finance the difference between borrow interest rate and supply interest rate is reserves charged on the interest accrued to a loan. Currently we don't charge reserve fee from a loan.
     1. Should we start charging a reserve fee so that a difference occurs between supply and borrow APY?
          - If yes, how do we decide the how much to charge as reserve fee? Should we consider making this a subject to governance voting?
          - If yes, should choose a different reserve fee for all pools or should we have one reserve fee that is applied to all pools?
* From the description above I understand there should be two separate addresses;
     1. Address One: A contract that stores the protocol earnings
     2. Address Two: Distributes protocol earning to the governance token holders.        
     
     What exactly is this address two? Another contract? A user? 
* In our protocol users make profit by redeeming their protocol tokens which they received from the pool when they first deposited money in a pool. The exchange rate between this protocol token and the actual earning is determined automatically by the protocol. How should I interpret the `parameterized ratio` in the phrase: `... to an address that distributes to governance token holders in a parameterized ratio` ?

#### Time Estimation
Can't give a time estimation until further clarification on topics listed in requirements.

#### Estimated Effort Point
Can't estimate an effort point until further clarification on topics listed in requirements.

#### Risk Factors
* We should clarify the behaviors expected by introducing more complex economy to the protocol.

### (Canceled) Package-5
***

> Important!!! This package is __CANCELED__ as a result of the meeting we've had with Agoric team.

> I mentioned this as `if necessary` in the bounty work plan. Couldn't find an answer in our records whether or not we'll implement this package. Putting this here as optional. We'll discuss this with Agoric team.

* Implement a UI for governance proposals and voting.

#### Time Estimation
20 working days, 20 x 8 = 160 working hours

#### Estimated Effort Point
30 Points

#### Risk Factors
* If I'm required to use the wallet-connection package in the sdk this might mean a lot of refactoring to the existing code.
