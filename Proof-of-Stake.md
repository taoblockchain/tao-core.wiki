# What is Proof of Stake?
Win a block, one must create a proof which might be validated by the network that satisfies certain conditions before anyone else.  This mathematical proof is known as "proof of stake" as the calculations involve a number of tokens, or "your stake," and how long it has been since your tokens last moved. 
## Economic Dynamics
Proof of stake is a sunk cost of network operation, as the ability to create new blocks is constrained to those who own some portion of the network tokens.  When the network was launched, 32,000,000 Tao tokens were created and sold in a modest public sale which provided initial distribution and monetization.  Every token created since has been minted by a network participant.
### Interest Rate
Each network participant is entitled to **4% guaranteed minimum annual interest** and as interest is paid with each block created based upon the tokens used in the proof calculation, those who are continuously attempting to win blocks may earn compound interest over the stated rate of 4%.

As a result of the dynamics of the proof computation smaller amounts of tokens may take some time to win a block and receive a reward.  The longer a token does not move, the greater its cumulative "weight".  For example, a token which hasn't moved in 30 days would have a greater weight than a token which hasn't moved in 3 days making it more likely for the 30 day token to win a block.

A cryptocurrency operates by grouping your coins by the transactions in which you received them, called "outputs." 
 If a user elects to attempt to solve the proof to win a block the client software will select outputs which have not moved in more than 72 hours.  

Tokens accrue interest even if they are not actively being used to compute proofs.  For example, tokens which are left dormant for five years will be due five years of interest and shall have a significant weight.
## Arguments Against
There are several arguments against proof of stake, but as with other consensus mechanisms such possible events may be avoided with the diligence of those who use and maintain the network.
### Short Range Attack
If one collects a significant number of tokens and split them into sufficient outputs they may be able to continuously mint blocks per their own protocol rules.  This is similar to "51% attack"
#### History in Tao
Tao suffered a short range attack within the first 120 days of operation, where an exchange which listed Tao attempted to gain economic superiority over the network after a community planned hard fork was executed. The exchange did not update their nodes even when given ample notice, and when the hard fork activated the exchange was split from the network as the exchange was staking user tokens (without compensating them).  A short battle then ensued between two exchanges for economic superiority and the ability to declare the "real Tao."  In the end, the offending exchange was forced to leave the Tao network as their chain did not gain consensus, which forced losses on their users.
### Long Range Attack
### “Fake Stake” Attacks
Tao isn't prone to "fake stake" attacks as a function of its specific design.  Vulnerability #1 relies upon the ability to cause the network to fork, which is a function of those PoS cryptocurrencies which have rapid block times. Vulnerability #2 is a function of PoS v3 networks and Tao is a PoS v2 network, which employs UTXO fracturing and retains the "chaintrust" score employed by PoS v1 networks.

Source: https://medium.com/@dsl_uiuc/fake-stake-attacks-on-chain-based-proof-of-stake-cryptocurrencies-b8b05723f806
### Quantum Computers
#### Block Emission
#### Elliptic Curve Cryptography