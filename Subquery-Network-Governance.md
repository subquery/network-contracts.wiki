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

When a community member votes, Snapshot checks the voting power held by that member at the specified block height，for example here at block 1676212 the voting power can be used to voting is 9.9B. For now we use erc20-balance-of voting strategy which means your voting power is the total number of tokens held and number of tokens locked.

<img width="1100" alt="Screen Shot 2022-08-05 at 12 44 36" src="https://user-images.githubusercontent.com/67722296/183003266-14bb76b6-aaf1-4b45-9385-d4208c9141e4.png">

<img width="1002" alt="Screen Shot 2022-08-05 at 12 46 00" src="https://user-images.githubusercontent.com/67722296/183003379-071330c5-2d43-4d06-b2cb-4acc1b80ebb8.png">

After success voting by sign via Metamask, the voting results can be visualized on the proposal page.

Although the voting result and information for every proposal are stored on IPFS which can be found on proposal page too.

After voting ends on Snapshot for the proposal, subquery Council members and subquery devs are executing the proposal according to the voting result via Acala Safe(Multisig Wallets).

### Snapshot Settings
At Setting page of Snapshot we can setup our voting strategy, add or remove proposal authors. We can even setup a threshold to allow our community members which have enough voting power to publish proposal.
In this case we can set subquery council members as snapshot Authors to allow them publish proposals.

<img width="658" alt="Screen Shot 2022-08-05 at 13 03 49" src="https://user-images.githubusercontent.com/67722296/183006090-ca22126a-7acd-41d9-b424-93bb7c65632d.png">

<img width="644" alt="Screen Shot 2022-08-05 at 13 04 01" src="https://user-images.githubusercontent.com/67722296/183006023-05ac13d2-f95f-4891-b66c-b1af7fd4569b.png">

<img width="644" alt="Screen Shot 2022-08-05 at 13 12 55" src="https://user-images.githubusercontent.com/67722296/183006129-734bfe58-b0ab-48a2-94f1-13ef0e25c004.png">

## Acala Safe(Multisig Wallet)
Acala Safe is a Multisig Wallets deployed on Acala Networks. Our Acala Safe(Multisig Wallet) is owned by the subquery council that represents the Subquery Community. 
Any operations to the subquery network should be sign and send by the subquery council via Acala Safe(Multisig Wallet).

### The workflow of send transaction via Acala Safe(Multisig Wallet)
We can send a transaction from the side bar to interact with any smart contract by provide contract address and ABI.

<img width="1448" alt="Screen Shot 2022-08-05 at 13 37 50" src="https://user-images.githubusercontent.com/67722296/183008836-c33c1db0-5bd4-43d0-b6b3-38133e8a1e8a.png">

<img width="546" alt="Screen Shot 2022-08-05 at 13 38 34" src="https://user-images.githubusercontent.com/67722296/183008909-75cf66f4-2385-4122-ac8d-6a25da9ad9d6.png">

Sent transaction can be founded on Queue tab of Transaction page and wait other owner sign and confirm it. 

<img width="1278" alt="Screen Shot 2022-08-05 at 13 41 15" src="https://user-images.githubusercontent.com/67722296/183009301-aaad044f-e539-45ef-9b27-932032754408.png">

After reached the requirement, any owner can pay the gas fees to execute the transaction.

<img width="1256" alt="Screen Shot 2022-08-05 at 13 48 27" src="https://user-images.githubusercontent.com/67722296/183010013-023f03d3-e7b7-4e3f-a6f4-bc49a942a377.png">


All history transactions can be founded on History tab of Transaction page.

### Add owners of Acala Safe(Multisig Wallet)
Every subquery council member are owners of our Acala Safe(Multisig Wallet).

<img width="1280" alt="Screen Shot 2022-08-05 at 13 24 42" src="https://user-images.githubusercontent.com/67722296/183007401-5afafebb-939d-4544-b1b9-3f29f93e83ad.png">

We can add owners of Acala Safe(Multisig Wallet) from setting page.

<img width="806" alt="Screen Shot 2022-08-05 at 13 27 27" src="https://user-images.githubusercontent.com/67722296/183007859-3b548f4e-fdd3-4835-b675-d9f9b538789a.png">

In the process of adding owners, we are able to set the required owner confirmation to send transactions. This also can be change via setting -> polices

<img width="1268" alt="Screen Shot 2022-08-05 at 13 34 58" src="https://user-images.githubusercontent.com/67722296/183008545-be412e66-ee6d-46cf-81e7-20811bbb4e94.png">








