Due: 03/23/2021 at 11:59pm (Note: You have a total of 4 late days that you can divide among the different assignments)

This assignment exists of two portions, the first part includes 3 questions that you have to answer. Type out your answers, we don't take handwritten answers. Please use proper latex formatting. Also, don't write books, answers should be concise and definitely shouldn't be longer than 1 page.

The second portion is a programming assignment, read the instructions closely. Everything should be self contained and easy to run for the checker, don't use any esoteric dependencies or run environments.

Everything should be submitted through Gradescope (Note: Written portion and Programming portion need to be submitted separately through Gradescope.)

## Written:
1.  **Feather Forking.** Feather forking is an adversarial mining strategy where
    a coalition of miners controlling a fraction α of the total mining power attempts to censor
    transactions by announcing: “If we see a block containing a transaction from our blacklist B,
    we will attempt to fork until we are 3 blocks behind the main chain.” This strategy can be
    shown in a probabilistic state machine:

    ![Forking](https://github.com/PratyushRT/blockchainsS21/blob/master/feather_forking.png)

    What is the probability that the censorship attack will succeed in terms of α?


2.  **Mix aggregation.** Suppose Bitcoin was changed such that
    transactions can have at most two inputs and two outputs. Alice,
    Bob, and Carol each have a single UTXO worth 1BTC. They want to mix
    their coins among the three of them so that three output UTXOs are
    worth 1 BTC each and they are perfectly shuffled. They decide to do
    the following: Alice and Bob post a transaction with their two
    bitcoins as input and two fresh addresses, X and Y, as outputs, each
    holding 1 BTC. Alice controls one address and Bob controls the
    other, but an observer cannot tell which is which. Suppose X is
    listed as the first output in this transactions. Next, Carol and the
    owner of X post a similar transaction: Carol's coin and coin X are
    the inputs, and two fresh addresses W and Z are the outputs, each
    holding 1 BTC. Carol controls one address and the owner of X
    controls the other. As before, an observer cannot tell which is
    which. They use Y,Z,W as the final shuffled coins.

    ![Mixer](https://github.com/PratyushRT/blockchainsS21/blob/master/Mixer.png)

    a.  What is the anonymity set for Z?

    b.  Assuming that each mix independently assigns equal probability
        to both outcomes, what is the probability that Alice controls
        address W?

    c.  Suppose at a later time it is revealed that Bob controls W. What
        else does this reveal?

For the following two questions, Research the attack mentioned in lecture
and provide a summary of the types of attacks which fall into this category.
Why does this attack not affect Proof-of-Work systems?

  3. **Idioms of Use.** Consider the transaction graph in the figure below – rectangles represent transactions, empty circles represent fresh addresses, and filled in circles represent addresses controlled by the named entity (i.e., A stands for Alice, B stands for Bob, and C stands for Carol). An edge labeled “change” means that the end node is the change address for that transaction, as identified by the heuristics discussed in class. Note that not every transaction has an identified change address.

  ![Graph](https://github.com/PratyushRT/blockchainsS21/blob/master/idioms_of_use.png)

      a.  Can an observer identify who was paid by Bob in the transaction marked (1)? Explain how or explain why they cannot be identified with 
          certainty.

      b.  Can an observer identity who paid Carol? Explain how or explain why she cannot be identified with certainty.

       

## Programming part:

Problem description available [here](https://github.com/PratyushRT/blockchainsS21/blob/master/Assignment2Programming/Blockchains_Assignment_2_programming.pdf). Starter code hosted [here](https://github.com/PratyushRT/blockchainsS21/tree/master/Assignment2Programming).