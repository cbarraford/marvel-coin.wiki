This is a specification for implementing a cryptocurrency that enforces two-factor authentication for any transactions via a new consensus algorithm called "Proof-of-Email" (PoE). This better secures an individual's or enterprise's funds from theft. For more on two-factor authentication (2FA), see [this](https://github.com/cbarraford/marvel-coin/wiki/Thoughts-on-Two-Factor-Authentication) wiki page. 

## Email Enabled Wallets
Each wallet needs a publicly known email address associated with it which is
signed with the private key of the wallet. This is stored within the
blockchain (or possibly off-chain on a separate chain). This email address can
be changed with a private key, but email addresses changes in the last X blocks are disregarded.
This ensures that a hacker cannot just change the email address to their own
address and transfer funds. It would enforce a delay before when the new email address takes effect (ie 14 days), giving the owner of
the wallet a warning of the email change and an opportunity move funds to a new wallet
before the hacker has an opportunity to steal their funds.

This is also helpful when people change email address or if their email provider
up and vanishes all of a sudden. In either case, people don't lose any of their funds.

This email address can be any email address. It can be your personal email
address or you can create a special address just for this wallet purpose (recommended). This
would help in maintaining anonymity. One approach could be creating a new
protonmail.com address that is public_key@protonmail.com (the max length of
an email username is 256 characters). One nice thing about this is if the
validator and the wallet owner both have a protonmail account, you
get end-to-end encryption with your message. It is recommended that you secure this email address with 2FA and a strong password.

An added benefit of this is you could send funds to an email address instead
of a public key. This makes it easier and more idiot proof to send funds between wallets (must enforce email uniqueness).

## Proof-of-Email Consensus Algorithm
Proof-of-email (PoE) is similar to delegated-proof-of-stake (DPoS). But instead of "votes" weighted by the amount of coins a witness has, "votes" are allowed by the confirmation of an email sent by a witness (confirmation details below). Any and all emails are confirmed by the wallet owner, and the transaction fee and minted coins are split evenly between the email senders that were confirmed by the wallet owner. This also gives the community the ability to pick and choose which witnesses they want to give the reward to, empowering them to effectively push out a witness(es) from the delegates. This also solves a common complaint of DPoS where it tends to make the developers richer. Emails sent by delegates must use [hashcash](http://www.hashcash.org/) to protect against spamming. Any clients should ignore emails sent without this proof-of-work in the email content.
A minimum of 6(?) emails must be confirmed in order to complete a confirmation (this may be configurable per wallet and stored on the blockchain, to be a larger number, with an upper limit). The ensures that a single witness doesn't have the power to move funds from a wallet even if they have stolen another user's private key. The 6th (or last) confirmed email is the witness who actually commits the actual block to the blockchain. Each delegate that had a confirmed email, gets the reward/coins for doing the work (split evenly).

While this may sound like it makes it really hard to transfer funds, due to confirm 6 emails, a special mobile email client can be developed to make confirming these messages easy and fast with a one-touch button, abstracting away all the email stuff in the background.

### Workflow
1) A wallet owner initiates a transfer of funds, it is committed to the "request of transfer chain" by the delegates. This includes the attributes you would see in a Bitcoin transaction, like inputs, outputs, signatures, etc. 
2) Any delegate can then create a one-time-use key pair, and email the private key along with the request chain transaction ID to the wallet owner. The delegate also commits the public key and request transaction ID to the "request of transfer chain".
3) The wallet owner receives these confirmation emails then signs the request transaction ID with the one-time-use private key in the email, as well as with their wallet private key and submit it to the delegates. Once, the minimum number of confirmations have been signed, the last confirmed email delegate adds the transaction to the third and final blockchain, called the "transaction chain". At this point, the funds are considered to be transferred, and the delegates get their reward (split evenly among the delegates that got their emails confirmed).

### Expiration
There should be a time limit (30min?) between when a request for transfer is made and when it can show up on the blockchain.

### Transaction Fees

Transaction fees only applied to transactions of the "transaction chain". This way expired
transaction requests don't cause the wallet owner anything (ie a hacker cannot steal a
private key and drain their wallet with bogus transfer requests). This
also incentivizes the validators to put confirmation transactions
into the block first ensuring less expired transactions. Also, by not putting
requests into the "request of transfer chain", they will not generate the ability to make money on
transactions on the "transactions chain".

# Flaws
 * A decentralized system is now coupled with a semi-centralized system (email). It is "semi" because it's not tied to a single email service or provider.
 * If you lose email access, you temporarily lost access to your funds, until
   you can update your wallet email address on the blockchain and wait the designated period of time before it becomes the active email address.
 * Having multiple transactions to have a single transfer of funds, does increase the amount of disk space needed to maintain the misc blockchains.