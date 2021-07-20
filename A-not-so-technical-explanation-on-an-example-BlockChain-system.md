## General
1. The idea of this repo is to help newbies and myself understand the core functionality of a blockchain system, without getting involved in the asynchronous nature of the blockchain protocol. This wiki touches on some technical issues on a typical blockchain system, but everything is conducted in synchronous (i.e. sequential) order.
2. In a short summary, the program first creates two **users** and one **miner**; it further creates a genesis block, which allocates some money to a user (bmm1). Then two users initialize three transactions between them, and the miner collects the transactions and mine a new block.
<p align="center">
    <img src="https://github.com/hsjharvey/Notes-and-Presentations/blob/master/Presentations/2021_blockchain_illustration.png">
</p> 

## Accounts: Private & Public Key and Address
(see ```./src/account_management```)
1. The concept of private and public keys comes from encryption. There are in general two use-cases
    - One can encrypt a message using a public key, and the private key can be used to decrypt it.
    - One can use the private to *sign* a message, and the public key can be used to verify the signature. (This is the use-case for a typical blockchain protocol).
2. A private-public key pair can be generated using some standard/protocol (e.g. RSA or ECDSA). Effectively it is a mathematical design in which we can generate two series of different random numbers. The two series of numbers are mathematically related and have the property such that it is easy to retrieve the public one from the private one while almost impossible to do the reverse operation.
3. From a finance and transaction perspective, I intend to explain the concepts using the following analogy: private key <=> bank password; public key<=> bank account number; address <=> bank card number. 
    - However, in the blockchain case, if one knows the private key(bank password), they can calculate the public key (bank account number).
4. An *address* is a series of masked (hashed) numbers from the public key. It is effectively an identifier that can be used to send/receive money from others.

<br />

## Transactions (Tx)
(see ```./src/transaction_management.go```)
```golang
type Transaction struct {
	From      string  `json:"From"`
	To        string  `json:"To"`
	Amount    float64 `json:"Amount"`
	Fee       float64 `json:"Fee"`
	TimeStamp int64   `json:"TimeStamp"`
	TxHash    string  `json:"TxHash"`
	Message   string  `json:"Message"`
	Signature []byte  `json:"Signature"`
	Accepted  bool    `json:"Accepted"`
}
```
1. A blockchain transaction is similar to a standard bank transfer. 
2. A hashstring is the first layer of the generic transaction validity protocol. In this repo, the hashstring is calculated as follows:
    - We first generate a string by attaching *From*, *To*, *Amount*, *Message* and *TimeStamp* together.
        - e.g. If From = "a", To="b", Amount=312, Message="aha", TimeStamp=52442, then hashstring="ab312aha52442".
        - Here the TimeStamp is the number of nanoseconds from now to 0:00:00 UTC on Jan. 1st, 1970  (UNIX format).
    - Then we use a hash function (SHA256) to convert the hashstring into a series of numbers.
    - The beauty of the hash function is that if the hashstring changes a little bit the hash will be massively different.
3. Once a transaction is initialized, the user may ***sign*** the transaction use the private key. This is the second layer of the generic transaction validity protocol.
    - Here we use the Keccak256 (used by Ethereum) to again mask/hash the HashString generated above.
    - Then we ***sign*** the transaction. The signature is another series of alphabet/number combination.
4. After the transaction is signed, it is sent to a pool where all pending transactions are, waiting for the miners to pick it up.
```golang
type MEMPool struct {
	pendingTransactions []Transaction
}
```
<br />

## Blocks
(see ```./src/blockchain_management```)

```golang
type Block struct {
	Index                   int           `json:"Index"`
	PreviousBlockAddress    string        `json:"PreviousBlockAddress"`
	TimeStamp               int64         `json:"TimeStamp"`
	MinerAddress            string        `json:"MinerAddress"`
	Nonce                   int           `json:"Nonce"`
	Difficulty              int           `json:"Difficulty"`
	BlockHash               string        `json:"BlockHash"`
	SelectedTransactionList []Transaction `json:"SelectedTransactionList"`
}
```
1. A block is simply a collection of transactions selected by the miner (in ```SelectedTransactionList```), along with some information.
2. Index is an integer to provide a human-readable way to identify where the block is in the blockchain.
    - In a Bitcoin system, it is referred to as *block height*.
    - Often you will hear the concept of *number of confirmations*, meaning how many blocks have been mined/confirmed after the block where the transaction belongs to.
3. Each miner initializes their own new block, and start to perform mining. The TimeStamp records when the first miner successfully mine/confirm the block.
4. The rest of the information will be explained separately in the following section.


<br />


## BlockChain
(see ```./src/blockchain_management```)

```golang
type BlockChain struct {
	Chain []Block `json:"Chain"`
}
```
1. A blockchain is a chain of blocks. Each confirmed block is pseudo-connected to the other via ```BlockHash``` and ```PreviousBlockAddress```, i.e. ```BlockHash``` in block 1 <=> ```PreviousBlockAddress``` in block 2.
2. A block can only be included on the blockchain if it is mined/confirmed.
3. The first block of a blockchain is called the ***genesis block***, in this case, it is hardcoded into the blockchain (see ```func CreateGenesisBlock```).

<br />

## Miner and Mining
(see ```./src/blockchain_management```)
1. The process of mining involves the following steps:
    1. Miners select transactions in the memory pool based fees.
    2. Mines verify the validity of each transaction based on two requirements:
        - If *From* address has enough balance to cover the *Amount* plus *Fee*.
        - If the *signature* can be verified.
    3. Miners compete against each other to solve a problem.
2. Transaction signature verification is not that trivial. To verify the validity of a transaction, the miner has to know the public key (recall the two use-cases in the above section.).
    - A naive way: *From* address adds the raw public key to the transaction. For privacy reasons obviously, the users do not wish to do that.
    - A more sophisticated way： given ```TxHash``` and ```Signature```, it is possible to recover the public key. We can then hash the recovered public key to re-generate the ```From``` address, and see whether it matches the ```From``` string printed on the original transaction. 
    - In this repo, the miner accepts two transactions (bmm1 send to bmm2), rejects the third one (bmm2 send to bmm1) because bmm2 has 0 balance.
3. As we mentioned, mining is a process of solving a problem. In this repo, the process is designed as the following:
    - We first generate a string, which consists of ```TimeStamp```, ```TxHash``` of all selected transactions, ```PreviousBlockAddress``` and ```Nonce```.
    - Note that ```TimeStamp``` changes objectively, ```Nonce``` is an integer that the miner wants to find to solve the problem, and all other strings are static.
    - We then use the SHA256 protocol to hash this long string to generate the ```BlockHash```
    - The objective here is to find a ```Nonce``` such that the result ```BlockHash``` has the first ***n*** sub-string of it to match the difficulty level.
        - e.g. if the difficulty level is set to be 2, then a successful ```BlockHash``` must start with ```"01"```; if the difficulty level is 3, then the successful ```BlockHash``` must start with ```"012"```.
        - Here the difficulty Obviously increasing the difficulty level requires the miner to conduct much more computations.
    - Once a ```Nonce``` is found such that the problem is solved, the miner declares successful mining of the block and sends the block to the blockchain.

<br />

## Notes on the differences and missing features
- As we mentioned, the most important feature that this repo missed upon is the asynchronous nature.
    - Treat a full-size blockchain application like a chat app.
    - The central system *listens* to all users, *distributes* work to miners and *broadcasts* message to all parties involved, all at (roughly) the same time.
    - To implement this feature, a network protocol like WebSocket or REST is required.
- The other missing feature is the distributed ledger nature of a blockchain system. Again this is related to the above bullet point. Once the first miner declares successful mining, it will immediately distribute the mined block to all miners for validation. The newly mined block will only be included once enough miners acknowledge the victory. 
- ***Transaction fee***: the receiver bears the fee.
- ***Block size***: I limit the number of selected Tx instead of the block size (easy to code). In BTC protocol, the block size is limited by 1MB; in Ethereum, the block size is subject to how many units of gas can be spent per block.
- ***Coinbase transaction/Block mining rewards***
    - In a BTC system, there is no explicit concept of ```sender``` or ```receiver```, instead it contains ```input``` and ```output```. BTC coinbase transaction contains a single input. This is input is not used, and it contains 32 bytes zeros as the previous tx. 
    - The ETH system employs a *state* system (A transfer eth to B, the state shifts), there is no *coinbase* transaction, so there is no transaction for mining reward. The miner who successfully mines the block simply *gets* a reward (say, 2 ETH), and the state simply *changes* to reflect the balance increments in the miner's account.
    - In this repo, I've created a ```coinbase``` account, and allocate some money at the beginning. In each block, the first transaction is a transaction from the coinbase account to the miner's account. In my opinion, it is easier to understand in this way (as if there is a central bank, which of course against the concept of decentralized finance).
- Building a full system requires much more beyond this mini example, here in this repo I build the minimum with the intention to understand the core concepts.

<br />

## Reference:

- [BlockChain in Python by Nathan Ang @CMU](https://github.com/nathan-149/CustomCrypocurrency/blob/master/gymcoin/blockchain.py)
- [Nonce and difficulty](https://medium.com/verifyas/what-you-should-know-about-nonces-and-difficulty-8c4ce499a766)
- [How does a blockchain work](https://consensys.net/knowledge-base/how-does-a-blockchain-work/)
- [Ethereum: siging and validating](https://medium.com/@angellopozo/ethereum-signing-and-validating-13a2d7cb0ee3)
- [Ethereum EOAs and public keys](https://ethereum.stackexchange.com/questions/56253/where-does-ethereum-store-eoas-and-public-keys)
- [Getting senders' public key in a smart contract](https://ethereum.stackexchange.com/questions/15149/get-public-key-of-msg-sender-in-a-smart-contract)
- [Recover ECDSA public key](https://stackoverflow.com/questions/51111605/how-do-i-recover-ecdsa-public-key-correctly-from-hashed-message-and-signature-in)
- [Ethereum implementation in Golang](https://goethereumbook.org/signature-verify/)
- [Bitcoin cookbook](https://github.com/bitcoinbook/bitcoinbook)
- [Ethereum contract call vs. transaction](https://ethereum.stackexchange.com/questions/765/what-is-the-difference-between-a-transaction-and-a-call)
- [Ethereum block data explain](https://www.anyblockanalytics.com/blog/why-reading-data-from-the-ethereum-blockchain-is-hard-and-how-to-speed-it-up/)