When The Subquery network launches, it will be governed by The Subquery Community and Subquery Council.

The below chart provides a practical overview of how a proposal moves through the Network Governance process:

![image](https://user-images.githubusercontent.com/67722296/182268717-5d112092-0e96-437d-a8f6-f497b670156d.png)

## proposal lifecycle

Any proposal starts from our Forum and can be proposed by either subquery Council members or community members.

If this proposal reaches rough consensus after forum discusses, subquery Council members are able to [propose the proposal on Snapshot](https://snapshot.org/#/subquerynetwork.eth) for community voting.

We need add Council members as snapshot Authors to allow them create proposals on snapshot.

About Voting strategy:
We can apply multiple voting strategy in Snapshot even implement our specific voting strategy, But at the beginning, we choose a simple and efficient voting strategy: erc20-balance-of, this strategy calculate the vote power based on the number of tokens held in the user account in a certain height of the blockchain. To encourage users to staking on our network, we implement an ERC20 token called vSQT that calculate user's locked SQT and hold SQT for Voting.

After voting ends on Snapshot, subquery Council members and subquery devs are executing the proposal according to the voting result.
