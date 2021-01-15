# Implementing the Kate Commitment based Data Availability Scheme
Suppose we have an existing blockchain system. Let it be a PoS based system implementing BABE/GRANDPA as the consensus layer. We discuss here the changes we need to make for it to act as the DA layer. 

<!---
## Notations and Parameters
`header`: A fixed sized block header.
`block`: A block containing `header`, a transaction set and other information. 
`field_element` and `field_element_size`
-->

## Block Generation
We need to modify the block generation algorithm. Let us assume there are two types of transactions in the system:
- `id:msg`: These are arbitrary length transactions containing data that needs to be hosted on the DA layer. It contains an application ID called `id` and the variable length byte string `msg`. Note that no logical correctness check is performed on such transactions.
- `txn`: These are transactions related to staking and slashing that validators perform. These are checked for logical correctness and are vital for chain functioning. 

For the block proposer, it performs the following steps:
1. It collects pending `txn` transactions from mempool, such that they are logically consistent (like balance and double spends), and puts it into an array of extrinsics.  
1. It collects `id:msg` type transactions and orders them such that messages with same `id` are placed together, i.e., the messages are sorted by `id`. Collects them into the existing array of extrinsiscs. 
1. It constructs a Merkle tree over the extrinsic array to get a `txn_tree` with root as `txn_root`. 
1. Each extrinsic is is broken into field elements. All the field elements are put inside an `n x m` sized data matrix called `D`, column-wise. (`D` is of fixed size, hence only that many transactions are collected which can be accommodated inside the data matrix). 
1. For each of the `m` columns, it interpolates `n` points to `2n` points, to get an extended data matrix `D_extended` of size `2n x m`. For each row in `D_extended` it produces a Kate commitment to get commitments `C[1], ..., C[2n]`. 
1. It keeps the `txn_root` and commitments `C[1], ..., C[2n]` inside the block header and `D_extended` inside the block, along with other data and metadata relevant to the blockchain functioning. 
1. Upon construction of the block, it proceeds as per the existing protocol.

It is important to note that this occurs as part of the block proposal mechanism (BABE in our case).

## Block Finalization
The validators participating in consensus, on receiving a block, needs to check whether the block was made according to the above rules. This is part of the finality layer (GRANDPA in our case).

Our DA scheme is collaborative. Hence, we depend on the collective task of the validators to verify the availability. In this regard, each validator is assigned a column of the data matrix randomly (based on VRF). The validator downloads the entire block but only verifies whether its corresponding column is correct or not. For this, it listens and gathers proofs (witnesses) for all rows (1 to n) of that column and then proceeds with verification. It also checks whether the Kate commitment extension is correctly given in the header. Upon verification, it signs approval and broadcasts it.

A block is finalized only if enough such approvals are gathered. This needs to be taken care by the GRANDPA layer. As the proof propagation and verification can be time consuming, we can have a delay in finality which is already part of existing GRANDPA/BABE system. 

## Interfaces
We need to provide some interfaces to the users/applications. 
1. Transaction submission: Along with normal transactions of type `txn`, the interface should also support arbitrary sized data of the form `id:msg`. If `id` is missing, the system should provide some interface to allocate an ID or handle such messages in a suitable manner. 
2. Message query: An interface for applications should provide all relevant messages in a block pertaining to a specific application ID. In particular, we should refer to Application Specific Data Retrieval mechanism as covered in the Technical Reference Documentation. 
3. Data chunk query: For light clients, the system should provide an interface to query arbitrary chunk of `D_extended`. When queried, the full node should provide a Kate commitment opening of the data chunk. In particular, if `D_extended[i][j]` is queried, the KC opening of it proves that `D_extended[i][j]` belongs to the `j`th location of `C[i]`. 

## Light Client
A light client needs to have guarantees that the data is available. In this regard, it can perform random sampling and gain a high confidence about the same. It proceeds in the following fashion:
1. Determines a confidence factor `s`. This gives it a probability of `1-2^(-s)` that the particular column of data it is querying is available. 
1. It selects a column `j` on which it needs a high confidence. It may even query across all columns if it wants guarantee for the whole block.
1. For each column `j`, repeats `s` times:
    - Query (or collect) data (with proof) of `(i,j)`th position of the data matrix for some random `i` (between `1` and `2n`). 
    - Verify given proof.

It may additionally propagate such proofs as part of gossip with other clients. 

# Implementing with Gossamer
## Block Generation 
Gossamer uses a trie data structure to store the transactions into the block. We should look into the following files:
- Trie Code: https://github.com/ChainSafe/gossamer/blob/development/lib/trie/trie.go 
- Wrapper to Trie: https://github.com/ChainSafe/gossamer/blob/development/dot/state/trie.go
- Block structure: https://github.com/ChainSafe/gossamer/blob/development/dot/state/block.go

# Implemeting with Substrate
## Overview of Denis' idea
To keep changes to the block authoring logic to a minimum, the following is done:
- Introduce a special transaction type to accept arbitrary data in a block. Block construction occurs as before. 
- Hack into the block import pipeline. Fetch transactions and allocate off-chain worker to construct Kate commitments. On completion, sign and put data matrix and Kate commits as a txn in a successive block. 
- Introduce a query type to fetch these Kate openings, etc. These queries are answered based on the block containing the commitment txn. Original queries with regard to the staking txns, etc., remain same as earlier. They are answered with respect to the original block. 

*Details*
- Need to ensure that Kate commitments are indeed put in a successive block. Have crypto-economic incentive to do the same. Perform slashing if not done. (How to do this?)
- Size restrictions on data matrix imposed using a custom weight function on extrinsics. Say, to put a ceiling on amount of data in a block, we can say weight of txn is 1 per byte and total block weight is 256*1024, if we want 256KB blocks.  
- Match the block and header traits with [these](https://substrate.dev/rustdocs/v2.0.0/src/sp_runtime/traits.rs.html#488) to prevent breaking other modules. 
