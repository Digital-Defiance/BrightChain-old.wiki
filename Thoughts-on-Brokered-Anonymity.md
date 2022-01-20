This page is a Work In Progress

Brokered Anonymity is what I've termed taking identity data, creating fractured copies of it and requiring, mathematically, a certain minimum percentage of shards to be able to reconstitute the original data. The identity data would be spread across the shards making any one shard useless for recovering data.

I've recently had a few thoughts I just wanted to get down and will write up better:
1) convolute and interleave the data across the shards
2) forget forward error correction and just use BrightChain plus the interleaving from 1. No shardholder would have any bytes that meant anything, and until sufficient shards are assembled, the data can't be unscrambled, let alone xored with the bright bytes. 


I've started a project called "Shart" which Neural/BrightChain will use.
https://github.com/FreddieMercurial/Shart

Side thought: We could just AES encrypt the data to be anonymized with a random key, put the data itself into brightchain, keep the key to the quorum- but somehow that key then needs to be sharded so a majority/specified percentage of holders must assemble to get the key/data. However, it is much harder to shard small amounts of data and the original concept was mathematically guaranteed anonymity with the original data gone, and meaningless data in its place unless the right number of trusted people assembled.
