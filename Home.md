# Mixing the Chains! Cross-Chain ZK Circuits in Remix
A Remix Workshop for Smartcon Barcelona
## What we will build
### The problem
A company runs a number of websites and has some public repositories with code on GitHub. It struggles with security issues and bugs. In order to get a grip on the situation it wants to invite some white hat hackers to regularly check the sites and the code, and find exploits. It also wants these hackers to check the exploits that others discover to see if they are valid. However, it discovers these hackers would like to remain anonymous to the company, and to each other, so no personal or professional conflicts arise from the process. These hackers have accounts on-chain that they want to be paid on, but not all of them are on the same chain as the company.
### The solution
To solve this, the company sets up a contract on a base chain, a hackergroup contract, allowing hackers to join the group anonymously. This contract allows the hackers to submit bugs. A bug contains a CID which points to IPFS where they publish a document outlining the bug. The other hackers can read these submissions and then either approve or reject the bug within a certain period of time. When enough votes are in, the bug is approved or rejected. The submitter will get paid based on the results of the vote. The voters will also get a reward payment in any case. This system can be expanded to setting conditions for pay-outs, reputation building and so forth, but that is beyond the scope of this project.
To submit data to the contract, the hackers need to provide a Zero Knowledge proof that shows they are actually members of the hired team. This is done using a Semaphore ZK trusted setup. 
Cross-Chain
To enable hackers to receive funds on another chain and also to send bugs from another chain to the main contract, we will create a hackerclient contract. This contract will enable the hackers to send their proof to the base chain from their own chain. This is done using the messaging system built into CCIP in Chainlink, for example from Avalanche Fuji to Sepolia. When they send this message they will specify which chain and address they would like to be paid on.
The hackergroup client will then pay the hackers on their own chain using CCIP technology from Chainlink. They will be paid in the supported token that Chainlink uses.
What We Will Learn in Remix
Scripting
Write typescript scripts to:
Deploy and compile contracts
Create trusted ZK setups using SnarkJS
Generate ZK proofs using Semaphore & SnarkJS
Use the filesystem
Interact with contracts
Testing
Use Chai and Mocha to write typescript tests for our project.
Write Contracts
Develop and deploy contracts on the internal VM, forked test networks, Ganache and networks supported by Chainlink. This will cover setting up the hackergroup and clients, as well as the CCIP contracts. 
​