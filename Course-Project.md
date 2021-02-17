<!---This list is preliminary and will expand over time

* Complete a thorough survey of the state of "Proof of Stake" in Ethereum
* Examine privacy issues with Bitcoin's Lightning Network
* State of mining: now vs 2018 peak of the hype. Is it still consuming way too much power?
* There are several "rollup" solutions being examined in Bitcoin. Analyze one in detail.
* Overview of theoretical definitions of blockchains (or public ledgers)? What's the best definition at this point, does it cover all blockchains?
* Solutions for fees on Ethereum. There are some ideas like GasToken and AnySender. Pick some and examine them or propose improvements.
* Study of decentralized exchanges. How do these work, what are the weak points. What improvements can we make?
* De-anonymization techniques for Zcash and Monero. What's the state of the art, what can you learn? How about active attacks?
* Study techniques for preventing theft at exchanges. What improvements could you propose?
* Algorithmic stablecoins. How do these work, how vulnerable are they, what could you do to improve them?
--->

The project topics list will be updated soon. Following are the tentative project submission milestones:

**Initial project proposal** will be due **Feb 26**. Feedback will be given on the initial proposal by Mar 2, and re-submissions if required would be due by Mar 7.

**Mid-term project** progress **due Apr 2**, feedback by Apr 5.

**Final submission** will be due **May 13.**

For each of the following topics, if the scope is not defined precisely, you should read the papers and systematize the progress in the topic. Any attempts to improve existing work are encouraged and would be greatly valued in general as well as for grading. We are also attaching resources to help you select topics. In general, the blog posts are a nice first introduction and the papers are what you should read and aim to improve upon for the project. The list of papers is not exhaustive by any means, you should look at and search for papers online. Feel free to discuss with us.

* Detailed analysis of shortcomings/vulnerabilities of existing **payment channels** like Lightning network. Survey of recent proposals that have strong cryptographic guarantees; their potential limitations and new directions. 
Blogpost: https://en.bitcoin.it/wiki/Payment_channels https://academy.binance.com/en/articles/blockchain-scalability-sidechains-and-payment-channels
Research Papers: 
https://arxiv.org/abs/2002.06564
https://eprint.iacr.org/2017/820.pdf 
https://eprint.iacr.org/2016/701
https://eprint.iacr.org/2020/1613.pdf
https://www.ndss-symposium.org/ndss-paper/anonymous-multi-hop-locks-for-blockchain-scalability-and-interoperability/

* Blockchains were supposed to be the holy grail of anonymity where transactions could never be tracked or traced. Over time, this claim has been argued against for Bitcoin and some other blockchains. To this end, privacy focused projects like ZCash and Monero were started. Study and analyze techniques in the area.
**a) Anonymity in blockchains**
Blogpost: https://www.gemini.com/cryptopedia/anonymity-vs-pseudonymity-basic-differences
https://en.bitcoin.it/wiki/CoinJoin
Research Papers: https://www.cs.purdue.edu/homes/akate/publications/BlockchainAccessPrivacy_preprint.pdf
https://ieeexplore.ieee.org/document/7546538
https://eprint.iacr.org/2016/824
https://dl.acm.org/doi/10.1145/3319535.3345655
https://smeiklej.com/files/login13.pdf
**b) Deanonymizing and privacy attacks**
Research Papers:
https://ieeexplore.ieee.org/document/7958588
https://dl.acm.org/doi/10.1145/3419614.3423262

* Improving blockchain scalability through zk rollups: ZK-Rollups are one of the options being developed for layer 2 construction that increases scalability through mass transfer processing rolled into a single transaction. 
Blogpost: https://docs.ethhub.io/ethereum-roadmap/layer-2-scaling/zk-rollups/

* Applications of **Time-based cryptography** to blockchains and cryptocurrencies: Time-based cryptography allows for the notion of time to be attached to cryptographic techniques. For example: Time-lock puzzles allow for messages to be encrypted upto a particular time, after which they are revealed. Recent progress allows for more sophisticated primitives like verifiable delay functions.
Research Papers: 
https://eprint.iacr.org/2019/735.pdf
https://people.csail.mit.edu/rivest/pubs/RSW96.pdf
https://eprint.iacr.org/2020/1563
https://drops.dagstuhl.de/opus/volltexte/2018/10153/
https://eprint.iacr.org/2018/601

* Verifiable random functions, randomness beacons and their applications: Randomness is an essential requirement in blockchains, for multiple different purposes. Any attacks on randomness can seriously compromise blockchains. Hence, verifiable randomness is a highly desirable functionality.
Blogpost: https://medium.com/algorand/algorand-releases-first-open-source-code-of-verifiable-random-function-93c2960abd61
Research Papers:
https://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Pseudo%20Randomness/Verifiable_Random_Functions.pdf
https://tools.ietf.org/id/draft-irtf-cfrg-vrf-06.html

* Complete a thorough survey of proof of stake in ethereum 2.0
Blogpost: https://www.coindesk.com/proof-of-stake
https://docs.ethhub.io/ethereum-roadmap/ethereum-2.0/proof-of-stake/
Research Papers:
https://eprint.iacr.org/2017/935.pdf

* Complete a thorough survey of proof of space in general with some focus on Chia network
Blogpost: https://en.wikipedia.org/wiki/Proof_of_space
Research Papers:
 https://www.chia.net/assets/proof_of_space.pdf
https://eprint.iacr.org/2015/528.pdf
https://drops.dagstuhl.de/opus/volltexte/2018/10152/

* Algorithmic Stablecoins security, vulnerabilities, assumptions and challenges: Stablecoins are cryptocurrencies which aim to maintain stable value over time. Motivated by the inflation and deflation of fiat currencies, stablecoins use algorithmic techniques to maintain their value. Some leading stablecoins today are Tether, Celo, Terra.
Blogpost: https://www.coindesk.com/what-are-stablecoins
Research Papers:https://arxiv.org/abs/1910.10098

* Privacy-preserving Smart-Contracts: These proposals of smart contracts provide privacy of transactions (and other actions on the blockchain) from the public view. 
Research papers: https://ieeexplore.ieee.org/document/7546538

* DeFi: Analyze DeFi applications. One possible direction could be decentralized lending platforms like dYdX and AAVE. Another could be on obtaining trustworthy price data , and how Chainlink provides it. This is what is called a blockchian price oracle, there are other kinds of blockchain oracles too.  https://arxiv.org/abs/2101.08778

 **The following are crypto-heavy projects, more suitable for someone with relevant background:**

* Detailed survey of theoretical definitions of blockchains and their security and analysis of assumptions: Different blockchains make different assumptions, some are reasonable and others not so much. Having theoretical definitions of various blockchain concepts allows for a thorough analysis and improvement of the underlying technical ingredients. Take inspiration from the formal analysis and definition of security properties from https://www.cs.umd.edu/~jkatz/THESES/amiller-thesis.pdf and cited papers.

* Use of Threshold Cryptography in Blockchains: Threshold cryptography allows for actions to be taken based on the decision of a minimum threshold of members in a group. For example: in a cryptocurrency wallet controlled by a group of n people, for some threshold t, if more than t-1 people sign a transaction then the tokens can be spent successfully. Look deeper into threshold cryptography literature (as well as multi-signatures) related to blockchains for recent improvements, attacks and challenges. Systematize existing literature and work on ways to solve some of the existing challenges. One interesting project which can be the main focus of the project is NuCypher.
Research Papers:
https://ieeexplore.ieee.org/document/9152696
https://eprint.iacr.org/2019/1328
https://eprint.iacr.org/2019/523.pdf
https://eprint.iacr.org/2019/514.pdf 

* Vector commitments, succinct proofs of membership: Vector commitments allow committing to a set of values while hiding them. At the same time proofs of membership can be produced for values in the committed vector. This becomes very useful for cryptocurrencies, for example, you might want to prove that your token is part of the unspent tokens (UTXO) set. Recent work aims to improve the efficiency of this primitive. 
Blogpost: https://alinush.github.io/2020/11/24/Catalano-Fiore-Vector-Commitments.html
Research Papers: 
https://eprint.iacr.org/2011/495.pdf
https://eprint.iacr.org/2018/1188.pdf
https://eprint.iacr.org/2020/149
https://eprint.iacr.org/2020/419.pdf 

