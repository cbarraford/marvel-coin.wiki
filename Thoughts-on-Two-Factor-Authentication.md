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