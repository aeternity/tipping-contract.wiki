# Basic Idea

The contract should save posts from users in its state. These "posts" contain a title, timestamp, sender and media (a list of urls). The contract can be called either directly from a user or from a 3rd party that provides a signature & public key from the original author. The contract should then expose the posts as if it would have been posted by the original author.

# Detailed Flow:

## Getting Data

There should be a static (dry runnable) endpoint that provides the full state of the contract.

## Submitting Information

#### Case 1: Author submits tip:

Contract provides an endpoint that saves the sender (public key), title (text), timestamp, and media (a list of urls).

#### Case 2: 3rd party submits a tip:

Contract provides an endpoint where someone can submit a tip for someone else. 

This use case is focused around paying the TX fees from the backend to allow users to submit posts without having a balance on their own. This is known to provide a security risk and the payment proxy in the backend will be shut down, if abuse is visible.

The contracts endpoint should take the same arguments as case 1 and the original author (public key) and the signature. The contract should then verify if the signature has been created by the private key associated with the author (public key). The signature should consist of the following parts: 
- length of the prefix
- prefix = "aeternity Signed Message:\n"
- length of the message (should be fixed to the blake2b hash length)
- the blake2b hash of the title and the media

It should reject the post if the signature can not be verified given the authors public key. When the signature is correct, the post should be saved with the author as "sender".