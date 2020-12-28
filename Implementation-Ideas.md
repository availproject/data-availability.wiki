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
1. It collects pending `txn` transactions from mempool, such that they are logically consistent (like balance and double spends), and constructs a Merkle tree over them to get a `txn_tree` with root as `txn_root`. 
2. It collects `id:msg` type transactions and orders them such that messages with same `id` are placed together, i.e., the messages are sorted by `id`. Each `id:msg` is broken into field elements such that each field element contains `id:data`. All the field elements are put inside an `n x m` sized data matrix called `D`, column-wise. (`D` is of fixed size, hence only that many transactions are collected which can be accommodated inside the data matrix). 
3. For each of the `m` columns, it interpolates `n` points to `2n` points, to get an extended data matrix `D_extended` of size `2n x m`. For each row in `D_extended` it produces a Kate commitment to get commitments `C[1], ..., C[2n]`. 
4. It keeps the `txn_root` and commitments `C[1], ..., C[2n]` inside the block header and `txn_tree` and `D_extended` inside the block, along with other data and metadata relevant to the blockchain functioning. 
5. Upon construction of the block, it proceeds as per the existing protocol.

## Block Verification
The validators participating in consensus, on receiving a block, needs to check whether the block was made according to the above rules. 

## Interfaces
We need to provide some interfaces to the users/applications. 
1. Transaction submission: Along with normal transactions of type `txn`, the interface should also support arbitrary sized data of the form `id:msg`. If `id` is missing, the system should provide some interface to allocate an ID or handle such messages in a suitable manner. 
2. Message query: An interface for applications should provide all relevant messages in a block pertaining to a specific application ID. In particular, we should refer to Application Specific Data Retrieval mechanism as covered in the Technical Reference Documentation. 
3. Data chunk query: For light clients, the system should provide an interface to query arbitrary chunk of `D_extended`. When queried, the full node should provide a Kate commitment opening of the data chunk. In particular, if `D_extended[i][j]` is queried, the KC opening of it proves that `D_extended[i][j]` belongs to the `j`th location of `C[i]`. 

# Implementing with Gossamer
## Block Generation 
Gossamer uses a trie data structure to store the transactions into the block. We should look into the following files:
- Trie Code: https://github.com/ChainSafe/gossamer/blob/development/lib/trie/trie.go 
- Wrapper to Trie: https://github.com/ChainSafe/gossamer/blob/development/dot/state/trie.go
- Block structure: https://github.com/ChainSafe/gossamer/blob/development/dot/state/block.go

# Implemeting with Substrate
## Overview of Denis' idea
To keep changes to the block authoring logic to a minimum, the following is done:
- Introduce a special transaction type to accept arbitrary data in a block
- The block authoring progresses as usual 
- When all full nodes receive a finalized block, take the txns inside the block, create the data matrix and Kate commitments and keep this auxiliary block along with the original block. 
- Introduce a query type to fetch these Kate openings, etc. These queries are answered based on this auxiliary block. Original queries with regard to the staking txns, etc., remain same as earlier. They are answered with respect to the original block. 

*Caveats*
- Hard to impose a size restriction on data matrix as the txns are already finalized when the matrix is being constructed. But no problem at PoC level. 
- The Kate commitment based design of the block and header does not go through consensus. This leaves the construction vulnerable to attack, but this can be fixed post PoC. 
