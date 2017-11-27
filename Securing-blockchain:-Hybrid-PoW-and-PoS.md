# Goals

+ Shall be decentralized  
+ Shall have fixed block creation time  
+ Shall not allow empty blocks or blocks with fewer transactions  

# PoS

## Description
We propose an age based Proof of Stake system.

+ A node that is staking with highest age shall win the block  
  + With support for little probability?  
+ If the stake's age is greater than 90 days, the stake's age is capped at 90 days  
+ A stake's age is reset to zero reset to zero after successful creation of a block  
+ Reward shall depend on how many transactions included with a cap on max rewards  

## Advantages
+ Energy efficient  
+ Supports loyalty for mining  

## Disadvantages
+ how to have fixed block times?  

# PoW

## Description

Bitcoin like proof of work with a hashing mechanism that is energy efficient and can be computed on average in target `blocktime` duration.

## Advantages
+ PoW has fixed block time  

## Disadvantages
+ What if nodes start creating empty blocks with no transactions?

# Hybrid

## Advantages

+ Fixed block time  
+ Energy efficient because newer stakes will never attempt to create blocks  
  + Waste of electricity and money  
+ Reward is based on transactions processed  