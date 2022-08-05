When The Subquery network launches, it will be governed by The Subquery Community and Subquery Council.

The below chart provides a practical overview of how a proposal moves through the Network Governance process:

![image](https://user-images.githubusercontent.com/67722296/182268717-5d112092-0e96-437d-a8f6-f497b670156d.png)

The Subquery Network Governance consists of two components: Snapshot(proposal and voting), Acala Safe(Multisig Wallets)

## Snapshot(proposal and voting)
### Main workflow

Any proposal starts from our Forum and can be proposed by either subquery Council members or community members.

If this proposal reaches rough consensus after forum discusses, subquery Council members are able to [propose the proposal on Snapshot](https://snapshot.org/#/subquerynetwork.eth) for community voting.

<img width="999" alt="Screen Shot 2022-08-05 at 09 13 26" src="https://user-images.githubusercontent.com/67722296/182980781-07b43eb9-bc84-404d-acf7-c43e2a4eba58.png">

<img width="995" alt="Screen Shot 2022-08-05 at 09 16 24" src="https://user-images.githubusercontent.com/67722296/182981085-4f9b9c84-ea22-4221-b6d7-35d344922202.png">

We can customize the voting choices and voting time period when submitting a proposal.

<img width="1001" alt="Screen Shot 2022-08-05 at 09 20 33" src="https://user-images.githubusercontent.com/67722296/182981451-1d3fd3ae-9ab6-453e-9428-903bfebdf454.png">

As long as sign via the MetaMask the proposal will publish and available to voting.

<img width="1006" alt="Screen Shot 2022-08-05 at 09 24 03" src="https://user-images.githubusercontent.com/67722296/182981844-96b0bb1a-01f7-4b1c-895b-a79bccc51a5b.png">

When a community member votes, SnapShot checks the voting power held by that member at the specified Block height，for example here is 1676212. For now we use erc20-balance-of voting strategy which means your voting power is the total number of tokens held and number of tokens locked.


We need add Council members as snapshot Authors to allow them create proposals on snapshot.

About Voting strategy:
We can apply multiple voting strategy in Snapshot even implement our specific voting strategy, But at the beginning, we choose a simple and efficient voting strategy: erc20-balance-of, this strategy calculate the vote power based on the number of tokens held in the user account in a certain height of the blockchain. To encourage users to staking on our network, we implement an ERC20 token called vSQT that calculate user's locked SQT and hold SQT for Voting.

After voting ends on Snapshot, subquery Council members and subquery devs are executing the proposal according to the voting result.
