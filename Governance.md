## Overview

DGEFI is a decentralized financial agreement dedicated to the governance of distributed green energy entity assets. The control of this protocol will be gradually handed over to the global green energy autonomy (DAO) organization, namely the DGE token holder, which means that the update of the protocol and fund management can only be carried out with the approval of the DGE holder.

## Governance methods

The governance process is through the website governance interface (Initiate suggestions) button to link to a third-party forum([Snapshot](http://snapshot.page/)). Firstly, submit a proposal for discussion. If the community expresses interest in the proposal and discusses and modifies the proposal, the proposal will be submitted[ (Snapshot) ](http://snapshot.page/). Secondly, the Out-of-chain governance, where DGE token holders can use their token balance to vote.

If you agreed [ (Snapshot) ](http://snapshot.page/) The proposal, then no code needs to be executed, that is, the approved operation can be taken.

If you need to deploy the code, the code will be reviewed when necessary, and then suggestions will be made through on-chain governance. At that time, the token holder will vote again to deploy the code.

## Timing 
Forum discussion: 1-3 days

​([Snapshot](http://snapshot.page/))Outside-chain voting: 3 days

Online voting: 2 days

Execution time locked: 12 hours

## Regarding to proposal initiation, deployment and execution

Initiator of the proposal: the holder must have 50,000 DGE tokens at least before he goes to a third-party forum([ (Snapshot) ](http://snapshot.page/)) to make a proposal on;

Proposal deployment: `MasterControlContractOnly` authorized addresses can be deployed;

Implementation of the proposal: for security reasons, `MasterControlContract` Only the owner has the right to enable execution.

## About entrustment
The composite governance module requires users to join the governance. In order to qualify their tokens for on-chain voting, token holders can vote by themselves or entrust the other party to initiate a proposal or vote on the proposal.

You can use the authorization interface of [dgefi.finance](https://dgefi.finance) to perform operations. If you are familiar with the code, you can also use etherscan to perform authorization.

## Legal votes
As to the number of legal votes for proposals and executions on the chain is based on the proportion of the valid votes that have obtained the voting qualification and participated in the voting to the total number of votes, the number of tokens that have voted is not affected by the number of inflated votes generated during this period or the number of votes reduced due to deflation.

To submit a new proposal, the user must entrust 50,000 DGE tokens to the governance.sol protocol. During the proposal period, the governance protocol will lock these proposal tokens for three days. Sponsors themselves cannot vote for their own proposals.

In order for the proposal to pass and be deployed and executed on the chain, it must be that the number of votes in favor is greater than the number of votes against.


