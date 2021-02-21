# Concept for GitHub voting protocol


### Rolls:

**Community-Member:** A member of the community who activly follows the project with an interest in the project getting further developed.

**Repo-Admin:** A member of the community (Owner, Admin, etc.) with higher administration priviledges.

**Developer:** A member or developer of the community who proposes a solution for an open issue by sending a pull request .



## Phase 1: Bounty funding

* A GitHub account creates an issue for a problem or a new feature
* If the owner or another authorised user of the repository considers the issue as relevant he can initiate the bounty process for this issue 
* The community is able to support the bounty with **ETH** to motivate developers to solve the issue. The developer can potentially get the collected bounty by solving the issue and getting his solution accepted by the community
* The **ETH** in the bounty is held within a smart contract for a specific amount of time to avoid short term manipulation of the bounty
* If no developer succesfully claimed the bounty the **ETH** is send back to the community members after a set amount of time has passed


## Phase 2: Issue claiming and solution

* While the community is crowdfunding a bounty the developer can decide at any time to try to claim the bounty if the amount is big enough for him
* When the developers decides to go for the bounty he's able to reserve the bounty by claiming the issue for himself. To be able to claim an issue he must satisfy the following conditions: 

> 1.  No other developer claimed the issue
> 2.  The developer has to pay a colleteral fee he can potentially loose if he doesn't finish his solution in time or the community doesn't accept hi solution

* After an issue got claimed by the developer he has a set amount of time to complete his solution and present it as a pull request to the community
* If he fails to finish his solution or it doesn't get accepted by the community he looses his colleteral fee which is then added to the bounty. The issue is set back to the begin of the claiming phase. 


## Phase 3: Pull request voting

* After a developer submitted his solution the community can vote by staking their knowledge tokens (KT) for or against the pull request
* A community member needs to votes with a comment on the GitHub page, votign without comment is not possible
* After a predetermined amount of time no stakes can be added to the bounty anymore
* Stakes can't be removed from the bounty, they are held within the smart contract until the voting is resolved


## Phase 4: Evaluation

### After the voting there can be 2 different outcomes: 

**Pull-Request got accepted:**

* The majority of the community voted to accept the pull request. The developer and the community members that vote for the pull request share the knowledge tokens thta got staked against the winning pull request
* The developer get a fixed percentual share of the KTs, the community shares the rest based on how much they staked themself
* The developer gets the entire bounty as reward for fixing the issue

**Pull-Request got denied:**
* The majority of the community voted against the pull request. The community members who voted **for** the denied pull request loose their KTs to the members who voted against it
* The developer looses his colleteral fee, which is then added to the bounty
* The issue is set back to the claiming phase


## Protocol diagaramm

![diagramm](https://i.ibb.co/5Fn3M87/Voting-V3-1.png)

