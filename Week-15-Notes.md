### Cryptology Terms

Cryptology: "lock and key" that protects data through "disguise"
- Cipher: method to disguise text
- Plaintext: the original text
- Ciphertext: the disguised text
- Encrypt: the process of disguising
- Decrypt: remove disguise

- Algorithm: Step-by-step procedure for calculations
> Flow chart calculations
- Key: a piece of information that determines the functional output of a cryptographic algorithm or cipher
- Hash function: an algorithm that takes an arbitrary block of data and returns a fixed-size bit string
> Message Digest: result of a hash function

### Cryptography and Computing

What do we want to preserve? 
- Confidentiality: using cryptography to keep data private
- Integrity: Crypto to ensure that data has not been altered
- Authentication: verify that user is who they claim
- Non-repudiation: ensure that user performed activity (proof that they cannot deny)
- Use encryption to prevent unauthorized disclosure of data
- Two common applications
> Encryption of data in transit
>
> Encryption of data at rest
- Two basic methods
> Symmetric Encryption (secret key)
>
> Asymmetric Encryption (public key)
- Some processes combine both types

### Encryption Schemes
Symmetric encryption
- A secret key (a number, word, or random string is applied to a message to change the content in a particular way.
- the same key is used to encrypt and decrypt messages
- Pros:
> Fast
>
> Simple
>
> Effective
- Cons: privately exchanging the key is a challenge 
> May require out of band channel

Symmetric encryption diagram

<img width="797" height="449" alt="image" src="https://github.com/user-attachments/assets/69a333f0-331a-4a95-9e7c-d9f46aea6e1e" />

Asymmetric Encryption
- Uses "key pairs"
> Public key - a key made available to anyone
>
> Private key - Only the key owner knows