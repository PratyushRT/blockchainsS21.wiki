Out: 5 April 2021

Due: 15 April 2021 - 11:59pm

For the following two questions, Research the attack mentioned in lecture
and provide a summary of the types of attacks which fall into this category.
Why does this attack not affect Proof-of-Work systems?

1. **Stake Grinding**

2. **Nothing At Stake**

3. **Ethereum Payment Channel** Consider a one-sided payment channel in Ethereum
   using a hash function `H`. The scheme works as follows: to  setup  the
   channel Alice chooses a random `x` and computes `y = H(n)(x)` (here `H(n)(x)`
   means iterating the function `H` `n` times starting at `x`, so that `H(2)(x) = H(H(x))`).
   Alice then creates a contract with `n` units of currency and embeds the value
   `y` in the contract (and sends `y` to Bob).  To pay Bob a total of `k` units (for `k < n`),
   she sends Bob the value `xk = H(n−k)(x)`.  Of course, Alice can send these `k` units one at a time,
   by sending `x1 = H(n−1)(x)` to Bob, then `x2 = H(n−2)(x)`, and so on. Each `xi` allows Bob to claim
   a unit of currency from the contract.

  * What security property should the hash function `H` satisfy to ensure that Bob cannot steal more money
    than Alice intended to give him?
  * As a function of n and k, how many hashes does the contract need to compute before distributing funds?
    How much data will Bob need to store?
  * In practice, we want to minimize the resources consumed by the contract as gas is expensive. Since the
    above scheme is a linear chain, you might guess that it can be improved using a tree structure. Describe
    an improved scheme using a Merkle tree that reduces the gas cost to only `O(logn)` hashes.  What are the
    storage and computation costs (in terms of n and k) for Alice, Bob?

4. **Deep Thought.** Imagine the scenario where you’re in possession of a magic box
  that contains within it the only kyber crystal. The box is closed and only opens when you can
  prove to the magic box that you’ve posted the Answer to the Ultimate Question of Life, the
  Universe, and Everything onto the bitcoin blockchain. Fortunately for you, you do know
  the Answer to the Ultimate Question of Life, the Universe, and Everything (unfortunately
  it’s not 42), but you don’t want to share it with the rest of the world by posting it onto the
  blockchain. How do you manage to obtain the kyber crystal without revealing the answer to
  the world? When this magic box was created, the creator put in it the state of the entire blockchain at
  the time (yes! the bitcoin blockchain existed back then). To prove to the magic box that the
  answer has been posted to the blockchain: 1) post answer to the blockchain; 2) wait for a
  single block to be mined after the block containing your answer; 3) input the entire chain into
  the box. The magic box verifies if the answer is on the blockchain (duh, it’s magic!), if input
  blockchain has the same prefix as the one it has, and that each block is valid with respect to
  the chain. Even though the box is magic, it is offline and has no concept of time.
  Does your strategy change if you now have to prove that there are 6 blocks following the
  block containing your answer?

5. **Secure Computation with Penalties.** In class we learned how to use Bitcoins
  to design fair secure computation protocols with penalties. We saw that for ![f1] the
  following is a secure fair three-party reconstruction protocol:

    ![Penalties](https://github.com/PratyushRT/blockchainsS21/blob/master/securePenalties.png)


  [f1]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_1<\tau_2<\tau_3
