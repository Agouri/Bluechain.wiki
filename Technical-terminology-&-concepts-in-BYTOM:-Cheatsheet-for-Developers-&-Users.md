 - [ ] Test 1
 - [ ] Test 2



1. UTXO (whole (+change) or merge) (BUTXO)
1. quorum
1. Faucet Mainnet/Testnet DONE
1. Tensority DONE
1. BMIP
1. Sidechain
1. xpub DONE
1. private (root) & public key DONE
1. control program
1. transaction types (control program)
1. smart contract DONE
1. Bytom Virtual machine
1. signature
1. ASIC-friendliness ?
1. Tensority
1. node - bytomd / bytomcli
1. API & websocket

## Knowing BYTOM doesn't need to be difficult!

Getting to experience a whole new Blockchain system & cryptocurrency, among the many others in the market, can be a daunting task. Every system has its own strengths and niches, each one does something differently to stand out from the rest, each one uses its own special terminology. **Users** can find this overwhelming.

This is also the case for **developers**, especially ones coming from more traditional, non-blockchain backgrounds, or ones that haven't been in the space for long.
And how can you develop your blockchain project on BYTOM effectively, if you're not confident with the terminology?

It is for this reason that I've began gathering a *lexicon* of BYTOM terminology, a **cheatsheet of different terms** that will be useful to you, either as a Dev or a User, and would've definitely helped me when I started developing on BYTOM!
I've also tried to include charts & graphs wherever I think they help with the explanation.

# Technical terminology & concepts in BYTOM: Cheatsheet for Developers & Users

We will begin with the more general concepts, and move on to the developer-specific ones.

### *Private Keys, Public Keys, xpub and root keys:* 
If you're in crypto, chances are you're familiar with [Public Key Cryptography (wiki)](https://en.wikipedia.org/wiki/Public-key_cryptography). It forms the security behind most cryptographic systems.

You know the importance of your **private key**, and that if you lose it or expose it to the public, people can get access to your funds. But you might have also experienced people in BYTOM's sub-reddit, discord or Telegram channel recommending you **to be careful with giving our your root public key or xpub, too**. Why is that?

Well first of all, the *root* keys are your initial Private key and Public key -- also called *master* keys. In reality, your root public key is created using your master private key, so in essence, only your root private key is really important here. Your master public key -- again, also known as your **xpub -- extended public key**, is calculated through applying `EdDSA`-`Ed25519` on your `SHA512` master private key. [More info for nerds, here (wiki)](https://en.wikipedia.org/wiki/EdDSA#Ed25519)

> But why should I also be careful of where I give my xpub? It's my public key! How else can I receive BTM on my wallet if people don't know by Public Key?

Remember that BYTOM, as with many other mature and serious cryptocurrency systems, not only respects transparency and security, but also **anonymity**. If people know of your one and only Master Public Key -- xpub, they can keep track of your payments, in-going or out-going. This breaches anonymity.

BYTOM takes care of this by creating **secondary (children) public keys**. You've probably seen the "Create address" button on your BYTOM wallet:
![Bytom children addresses](https://i.imgur.com/ogay5XG.png)BYTOM allows you to create "chidren"/derived addresses **whenever you like**, and as with Bitcoin, it is considered good practice to *use them only once, then create a new one (whenever someone wants to send you a payment)*. It is mathematically improbable to run out of new addresses, or hit an existing one.

You are the master of all these children addresses, and you control the funds sent to each and every one of them -- however, people **cannot** see/calculate that the children addresses were derived from your **xpub**, therefore preserving your anonymity.

### *Equity and BYTOM Smart Contracts*

Like many other Developer-oriented blockchains, BYTOM allows programmers to write and deploy Smart Contracts onto the chain.
Smart Contracts are pieces of script, fully transparent to everyone, that perform *conditional* operations and transfers on chain assets -- much like a user can make a transaction on the BYTOM blockchain, Smart Contracts lock or unlock and transfer assets based on logical arguments.

Smart Contracts are written in the **Equity** language, a high-level scripting language that is probably also [Turing Complete (wiki)](https://en.wikipedia.org/wiki/Turing_completeness), but I haven't bothered to prove it.

### *Tensority*

Tensority is the Consensus mechanism for BYTOM. It's the algorithm according to which blockchain participants decide on if a new block is valid or not.

Bitcoin uses its well-known Proof of Work -- PoW consensus mechanism, other coins like NEO use dBFT (a subset of Proof of Stake -- PoS).
BYTOM also uses a **specialized PoW algorithm**, with a different approach: They want to keep it ASIC-friendly, and promote ecosystemic growth and health. ASIC stands for [Application-Specific Integrated Circuit (wiki)](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit) and they're the specialized clusters of processors that do one thing very well (Hashing -- "Mining"), and do everything else *really* inefficiently (unlike your computer's general-purpose CPU).

For Bitcoin's PoW, ASICs waste (on purpose) a lot of effort and energy to find correct hashes for blocks, and get rewarded. **BYTOM pushes this one step further**. What if all that work could also be used for something else, and the ASIC itself needn't be so weirdly specific?

BYTOM's Tensority uses Matrix multiplications and transpositions to generate work for its Proof of Work Scheme. You know what other field in Computer Science primarily does Matrix multiplication and transposition calculations, all the time?
**Artificial Intelligence.**

BYTOM's PoW approach with Tensority seeks to:

 - Enable hardware acceleration on AI systems through ASIC's that are simultaneously mining for BYTOM (load sharing or 2-birds-with-1-stone calculations).
 - Stimulate AI hardware advancement and chip manufacturing in general, as an incentive.
 - Allow for AI ASICs to be used for PoW calculations, and vice-versa -- Thus, reducing fully specialized machine and allowing for a more general, economical approach to PoW.

For the more mathematically inclined among you, BYTOM has released an Academic paper on the specifics of the Tensority algorithm, [available on their main site](https://bytom.io/wp-content/themes/freddo/book/tensority-v1.2.pdf).
Don't worry about the size, the paper itself is about 20 pages long. The rest of the 100 pages are the Data dump appendix, that they had to include in the paper.

### *Mainnet/Testnet and Faucets*

BYTOM operates multiple chains. The most well-known one is the **main chain**, the one you have your BTM on, also called the **Mainnet**.

For developers wanting to explore and develop, there is a chain that works identically with the main chain, called the **Testnet**. This is where all of us developers start coding and deploying/trying out our Smart Contracts, before pushing our projects on the Mainnet.
BYTOM also operates the **GM chain**, but I haven't had a chance to explore that yet.

The Testnet also has a **faucet**. An automated system that gives you **Testnet BTM assets** to use for your Smart Contracts, pay your gas costs and play around while developing. They work the same way as Mainnet BTM, but of course, don't have a monetary value.

### *BUTXO (BYTOM Unspent Transaction Output)*

This is one of the most misunderstood concepts, and I'll try to keep my description short. BYTOM's UTXO model is similar to Bitcoin's UTXOs.

UTXO stands for **U**nspent Transaction (**TX**) **O**utput.
Let's imagine a **Transaction**, the number one method of currency transfer on the Blockchain, and something you're surely familiar with:



# Markdown extensions

StackEdit extends the standard Markdown syntax by adding extra **Markdown extensions**, providing you with some nice features.

> **ProTip:** You can disable any **Markdown extension** in the **File properties** dialog.


## SmartyPants

SmartyPants converts ASCII punctuation characters into "smart" typographic punctuation HTML entities. For example:

|                |ASCII                          |HTML                         |
|----------------|-------------------------------|-----------------------------|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|


## KaTeX

You can render LaTeX mathematical expressions using [KaTeX](https://khan.github.io/KaTeX/):

The *Gamma function* satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral

$$
\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
$$

> You can find more information about **LaTeX** mathematical expressions [here](http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference).
