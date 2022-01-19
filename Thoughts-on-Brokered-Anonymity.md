This page is a Work In Progress

Brokered Anonymity is what I've termed taking identity data, creating fractured copies of it and requiring, mathematically, a certain minimum percentage of shards to be able to reconstitute the original data. The identity data would be spread across the shards making any one shard useless for recovering data.

I've recently had a few thoughts I just wanted to get down and will write up better:
1) convolute and interleave the data across the shards
2) forget forward error correction and just use BrightChain plus the interleaving from 1. No shardholder would have any bytes that meant anything, and until sufficient shards are assembled, the data can't be unscrambled, let alone xored with the bright bytes. 


- Input Data
- Scramble the data using known seed PRNG sequence swaps
- If desired percentage is 2/3, create a total of 3 copies of the input data, end to end
- Brighten Data
- Distribute brightened shards to quorum