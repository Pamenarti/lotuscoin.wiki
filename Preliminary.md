## Computational puzzle
In Bitcoin networks, all transactions in a block are stored in the form of a merkle tree, and the root of the tree is stored in the block header. Any miner who wants to generate a new block in the blockchain must figure out a computational puzzle. The computational puzzle in Bitcoin contains a double SHA-256 computation for each block. As shown in Eq. (1), every miner is required to compute an output value (i.e., 
) no larger than a threshold (denoted by 
) which indicates the difficulty of the Bitcoin network [[31](javascript:;)].

<html>
<body>
<!--StartFragment-->

<math xmlns="http://www.w3.org/1998/Math/MathML">   <mtext>SHA-256</mtext>   <mo stretchy="false">(</mo>   <mi>M</mi>   <mi>e</mi>   <mi>r</mi>   <mi>k</mi>   <mi>l</mi>   <mi>e</mi>   <mo>+</mo>   <mtext>SHA-256</mtext>   <mo stretchy="false">(</mo>   <mi>P</mi>   <mi>r</mi>   <mi>e</mi>   <mi>B</mi>   <mi>l</mi>   <mi>o</mi>   <mi>c</mi>   <mi>k</mi>   <mo stretchy="false">)</mo>   <mo>+</mo>   <mi>N</mi>   <mi>o</mi>   <mi>n</mi>   <mi>c</mi>   <mi>e</mi>   <mo stretchy="false">)</mo>   <mo>&#x2264;<!-- ≤ --></mo>   <mi>D</mi>   <mo>,</mo> </math>
--


<!--EndFragment-->
</body>
</html>

in which Merkle refers to the "merkle root", and PreBlock indicates the Block ID for the last connected block. With this hash value, we can track all transactions stored in this block.

Technically, in order to get a block reward, a miner has to generate a random nonce value to satisfy the requirement of the computational puzzle. The randomness feature of SHA-256 computation in the puzzle makes it nearly impossible for miners to perform the inverse operation [[9](javascript:;)]. Even a slight change in the input can result in a completely different output. Hence, the only approach for miners to find the required nonce values is exhaustion, which usually consumes a huge amount of computational power. The difficulty of the computational puzzle is dynamically changed in the Bitcoin network. To be specific, whenever every 2016 blocks are mined, the difficulty in the Bitcoin network is adjusted such that is average mining time per block is regulated to be 10 minutes [[51](javascript:;),[10](javascript:;)].

## Pool mining

Mining pool is a kind of infrastructure for Bitcoin and other virtual cryptocurrencies, and its significance is to enhance the stability of Bitcoin mining and stabilize miners' revenues. Over the past three years, there has been a dramatic increase of computational power in the Bitcoin network [[30](javascript:;)]. The difficulty of the Bitcoin network has been growing fast correspondingly, which causes a great variance of revenues in solo mining. In particular, solo miners could hardly mine a block for years [[40](javascript:;)]. Thus, most miners choose to gather their computation power together in the form of mining pool to raise the probability of finding a new block. Once a block is successfully mined in the mining pool, the pool manager fairly distributes the reward to the participants corresponding to their expended computation efforts. Hence, in a long-term period, the miners in the mining pool can obtain more stable revenues than performing solo mining [[29](javascript:;)]. For example, the Bitcoin network hash rate is 5094526985 GH/s on Jun 17, 2017 [[51](javascript:;)]. Suppose a miner gets a powerful Antminer S9 mining equipment which has a hash rate of 13.5 TH/s. It still takes this miner about 7.2 years to mine a block and get the 12.5 BTC reward in average via solo mining. However, if this miner uses the Antminer S9 to join the mining pool with 15% of the total network computational power, the revenue would be ＄13.055 per day without considering the pool service fee. That is, miners can receive more rewards by participating in a mining pool.

In a Bitcoin block, the first transaction of the Merkle Tree, which is called a coinbase transaction, is used to record the block reward when a miner successfully mines a new block. In the pool mining scenario, the pool manager points the block reward to his own public key in the coinbase transaction and assigns the pool's puzzle to the participants. Under this situation, if a malicious miner figures out a full solution and points the block reward to himself in order to swallow the block reward, the change of the transaction causes a difference of the merkle root value in the block header. As a reslut, the originally found nonce value is no longer a solution to the Bitcoin's puzzle. In other word, this new block can not pass through the verification process of other miners, indicating that any miner in the mining pool cannot possess the block reward without sharing with others when he finds a full solution. Therefore, a miner must perform solo mining if he wants to obtain a full block reward. This feature ensures that a block reward processed by the pool is only distributed by the pool manager.

## Share
Share is the minimum workload as defined in the mining pool. In order to share the reward of BTC, a miner should submit at least one share to the pool manager, and the amount of the reward he can earn is determined by the distribution mechanism the mining pool adopts. As aforementioned, the computational puzzle requires miners to figure out a value less than the network difficulty.

Specifically, the difficulty level of mining a Bitcoin block can be expressed by the number of leading zeros of the blockhash. For example, for the 500155 block, there are 73 leading zeros, so the difficulty level of this puzzle is 
. However, when a miner is mining in a pool, he is given an easier difficulty level which is generated by the pool manager. For instance, he only needs to find out a solution with 50 leading zeros. Each solution that meets the pool difficulty level is called a share. Thus, in the above example, finding a share is 
 times easier than finding the original solution. By collecting shares, the pool can verify how much work the participants have done.


## Full Solution
Once a share meets the difficulty level of Bitcoin puzzle, this share is considered as a full solution. With the full solution submitted by the miner(s), the pool manager can get the 12.5 BTC block reward and then distribute it to all the participants in the pool. In most cases, the expected reward of submitting a full solution is the same as that of submitting a share.
