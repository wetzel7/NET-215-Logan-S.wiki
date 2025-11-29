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
- Any message encrypted using the public key can only be decrypted by the matching private key
- Any message encrypted using the private key can only be decrypted by the matching public key
- Pros: easy key exchange
- Cons: Slower, more complex

Asymmetric Encryption diagram

<img width="832" height="454" alt="image" src="https://github.com/user-attachments/assets/05c64ff5-9956-4337-aa66-1b2796c9d6e3" />

### Digital Certificates

Q: how do you share public keys?

A: Generally, we use digital certificates
- Identifies a user or server (subject)
- Contains information such as:
> org name
>
> org that issued cert
>
> subject's email address and country
>
> subject's public key

### What is TLS

Transport layer security (TLS)
- Cryptographic protocol designed to secure network traffic
- Layer 6 protocol (through there is some debate over this)
- Relies on both symmetric and asymmetric encryption
> Uses asymmetric encryption to exchange a symmetric key
>
> Uses symmetric encryption to encrypt the rest of the communication
>
> Best of both worlds

### How TLS works

1. Client and server go through usual 3 way handshake
2. Client sends client hello message containing:
> the version of tls it supports
>
> Session ID to use for the connection
>
> Random number to use for the symmetric key encryption later
3. Server responds with a Server Hello message containing:
> Version of TLS to use for the connection
>
> A second random number for symmetric key encryption
4. Server sends a digital cert containing its public key
5. Server sends a server hello done message to indicate that its finished
6. The client sends a pre-master secret to the server
> Secret is encrypted with the server's public key, so only it can read it
>
> The master key for the session can then be generated using the pre-master secret and the random numbers exchanged earlier
>
> This is the symmetric key used for the rest of the connection
7. Client sends a handshake finished message to indicate that it's done and ready to encrypt data
8. Server will send its own handshake finished message
9. Now able to send encrypted data

- What TLS doesn't protect/encrypt 
> IP addresses of client and server
>
> Ports of client and server
>
> Relative size of the files/sites you receive
>
> the DNS request your browser may have made to connect to the server

- Certificate Authorities (CAs)
> Entities that issue digital certificates to organizations
>
> Act as a trusted third party
- Many of these CAs are baked into your browser so it can automatically choose who (& who not) to trust
- You can generate self-signed certificates, but browsers won't trust them by default