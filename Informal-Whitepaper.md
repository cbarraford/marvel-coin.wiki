Marvel Coin Informal Whitepaper
========
This is a specification for implementing a cryptocurrency that enforces two-factor authentication for any transactions. This would better secure an individual's or enterprise's funds from theft.

## What is Two-Factor Authentication?
Two-factor authentication (also known as 2FA) is a method of confirming a
user's claimed identity by utilizing a combination of two different
components. Two-factor authentication is a type of multi-factor
authentication.

Typically, 2FA is "something you know" and "something you have". A simple
example of this is visiting an ATM. When you go to an ATM you have two things
that are required to pull money out of the machine, your debit card, and your
PIN. The debit card, being "something you have", is a physical object. While
your PIN is "something you know", something that doesn't exist physically
and only exists in your memory.

Many online websites implement 2FA such as Gmail, Facebook, and Coinbase.
While each of these implements their 2FA slightly different from each other,
they generally work the same way and all utilize one-time use password (or pin). That
is they have the username and password ("something you know") and a
[Time-based One-time Password
Algorithm](https://en.wikipedia.org/wiki/Time-based_One-time_Password_Algorithm)
(also known as TOTP) is "something you have". How this works is by providing a
small randomly generated string (ie "AHV5JG83GQB63M") by the service (ie
Gmail) as a "shared secret" between you and the service. You can take that
string along with the current date and time and generate a 6-8 digit pin that
changes every 30 seconds or so (which is what [Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator) does).

The problem with this approach of 2FA with a public ledger, you
cannot have a shared secret as you can with a centralized service like Gmail.
So using an app like [Google
Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator) will not
work for a decentralized public system.

## Isn't MultiSig 2FA?
MultiSig is the requirement of multiple private keys to authorize a transaction. This is not proper 2FA all signing keys are "something you have" since no one memorizes what their keys are. Furthermore, they are both static and don't support the concept of [HMAC-based
One-time Password
Algorithm](https://en.wikipedia.org/wiki/HMAC-based_One-time_Password_Algorithm) (or HOTP).

## Why Should We Have 2FA for Cryptocurrency Transactions?
Even the most avid crypto enthusiasts will acknowledge that the system is not
perfect. One major issue is the potential for theft. In order to
steal an individual's funds, all that is required is getting access to their
private key (aka wallet). While there are best practices for how to store your
wallet securely, not everyone does it well, and even ones that do still have
that potential of getting their funds stolen.

While its impossible to know the total amount of stolen funds; In the famous
Mt. Gox hack, 650,000 bitcoins were stolen which today (Dec 2017) is worth
over 10 billion dollars. And that is just a single event.  Earlier this month,
NiceHash got another $70 million stolen. In addition to the big guys getting
hacked, individuals have their personal wallets stolen.  One individual
claimed to have $400,000 stolen while being on a public WiFi.

By enabling 2FA on these wallets, having just the private key would not be
enough to steal any of these funds.

In addition, this threat creates FUD (fear, uncertainty, and doubt) in the
community which slows the adoption rate and therefore the price of any
cryptocurrency. In some ways, it's not as secure as putting your money in an
institution like a bank (although one could argue that the government can take
your money as Cyprus did in 2013). But the money in the bank of professionally
secured and insured which makes people feel more comfortable about putting
large amounts of money in it.

# How Would 2FA Work?

## Email Enabled Wallets
Each wallet needs a publicly known email address associated with which is
signed with the private key of the wallet. This is stored within the
blockchain (or possibly off-chain on a separate chain). This email address can
be changed with a private key, but email addresses declared in the last X blocks are disregarded.
This ensures that a hacker cannot just change the email address to their own
address and transfer funds. It would enforce a delay before the new email
the address takes effect (ie 14 days(?)), giving the owner of
the wallet a warning of the email change and an opportunity move funds to a new wallet
before the hacker has an opportunity to steal their funds.

This is also helpful when people change email address or if their email provider
up and vanishes all of a sudden. In either case, they don't lose all of their funds.

This email address can be any email address. It can be your personal email
address or you can create a special address just for this wallet purpose (that would be recommended). This
would help in maintaining anonymity. One approach could be creating a new
protonmail.com address that is public_key@protonmail.com (the max length of
an email username is 256 characters). The nice thing about this is if the
 validator and the wallet owner both have a protonmail account, you
get end-to-end encryption with your message. It is recommended that you secure this email with 2FA and a strong
password.

An added benefit of this is you could send funds to an email address instead
of a public key. This makes it easier and more idiot proof to send funds between wallets (must enforce email uniqueness).

## Proof-of-Email
Proof-of-email (PoE) is similar to delegated-proof-of-stake (DPoS). But instead of "votes" weighted by the amount of coins a witness has, "votes" are allowed by the confirmation of an email sent by a witness (confirmation details below). Any and all emails are confirmed by the wallet owner, and the transaction fee and minted coins are split evenly between the cemail senders that were confirmed by the wallet owner. This also gives the community the ability to pick and choose which witnesses they want to give the reward to, empowering them to effectively push out a witness(es) from the delegates. This also solves a common complaint of DPoS where it tends to make the developers richer. Emails sent by delegates must use [hashcash](http://www.hashcash.org/) to protect against spamming. Any clients should ignore emails sent without this proof-of-work in the email content.
A minimum of 6(?) emails must be confirmed in order to complete a confirmation (this may be configurable per wallet, to be a larger number, with an upper limit). The ensures that a single witness doesn't have the power to move funds from a wallet even if they have stolen another user's private key. The 6th (or last) confirmed email is the witness who actually commits the actual block to the blockchain. A custom email client can be developed to make confirming these messages easy and fast.

### Workflow
1) A wallet owner iniates a transfer of funds, it is committed to the "request of transfer chain" by the delegates. This includes the attributes you would see in a Bitcoin transaction, like inputs, outputs, signatures, etc. 
2) Any delegate can then create one-time-use key pair, and email the private key along with the request chain transaction ID to the wallet owner. The delegate also commits the public key and request transaction ID to the "request of transfer chain".
3) The wallet owner recieves these confirmation emails then signs the request transaction ID with the one-time-use private key in the email, as well as with their wallet private key and submit it to the delegates. Once, the minimum number of confirmations have been signed, the last confirmed email delegate adds the transaction to the third and final block chain, called the "transaction chain". At this point the funds are considered to be transferred, and the delegates get their reward (split evenly between the deletgates that got their emails confirmed).

### Expiration
There should be a time limit between when a request of transfer is committed to the blockchain, and when the the final block is added to the "transaction chain".


### New Transaction Input Format

In a standard cryptocurrency transaction, you have to reference past
transactions (aka inputs) of funds going into the wallet to ensure that the
wallet we are sending from has enough funds in it to send the amount of funds.
The new input format now requires only confirmation transactions (which are
linked already to their transfer transactions).

### Transaction Fees

Transaction fees only applied to transactions of the "transaction chain". This way expired
transaction requests don't cause the wallet owner anything (ie a hacker cannot steal a
private key and drain their wallet with bogus transfer requests). This
also incentivizes the validators to put confirmation transactions
into the block first ensuring less expired transactions. Also, by not putting
requests into the "request of transfer chain", they will not generate the ability to make money on
transactions on the "transactions chain".

# Flaws
 * A decentralized system is now coupled with a semi-centralized system (email). It is only "semi" because its not tied to a single email service or provider.
 * If you lose email access, you temporarily lost access to your funds, until
   you can update your wallet email address.
 * Having multiple transactions to have a single transfer of funds, increases
   the amount time it takes to transfer funds as well as having a larger requirements of disk space due to the multiple blockchains.