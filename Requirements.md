Welcome to the Blockchain-Project wiki!

# 1. Define Properties
## People involved:
* Client (Trust Provenance)
   * Harvey Thomas
* Product Owner (Tutor)
   * Ines Castano Gomez
* Scrum Master (Changes weekly)
* Scrum Team (BLOCKCHAIN6)
   * Pearlyna Lim Pei Er (a1762805)
   * Alex Hu (a1766749)
   * Huy Bui (a1770000)
   * Tam Tran (a1743537)
   * Wendy La (a1771214)
   * Duy Tran (a1765179)
   * Jophiel Larena (a1754546)
   * Jenny Tran (a1771299)
   * Zihan Zawad (a1772554)

## Roles:
Subject to change in rotations

### Backend
* Huy
* Duy
* Zihan
* Alex

### Frontend
* Jenny
* Pearlyna
* Wendy
* Tam

### Full-stack
* Joph

## Current Status/Progress
* Transformed UI mockup design into static HTML pages with basic CSS
* Integrated Hedera Hashgraph with backend
* Ability to flatten PDF as image, splitting the file into blocks and applying a hashing algorithm
* Efficient use of Communication channels, maximising use of app extensions to improve collaborations (ie. shared files, calendar invites)
* Consistent contribution from team, managing backlog and sprint board
* Regular reviewers for each task

# 2. Define Goals
Our goal: 
***
> **"To Provide document authenticity/certification functionality to customers to certify documents in a trustless manner."** 
***
 The project aims to provide a safe and secure way of authenticating and handling the exchange of sensitive or confidential information that is often in the form of legal documents. Document Anchoring in Blockchain allows documents to be combined into a secure object using encryption and protected by the Blockchain. It is achievable by relying on hashing technology that does not require everything on-chain, but instead, periodically sends unique hash values of off-chain data to the blockchain. In doing so, storing hash values as opposed to original information can further preserve data privacy and security. Ultimately, the project vision is to build a system that ensures data integrity and provides traceability in pdf documents. PDF files should be hashed and stored on a blockchain, where the reference to the block can be returned and saved into a database for future reference. In the future, it should be possible to take this reference and compare it to a document hash (ie. Digital fingerprint), to see if a PDF file was tampered with or not.

# 3. Define the Need
* Many industries and sectors require document authenticity to confirm the interactions made through legal entities
* Legal agreements, trade deals, and contracts are often described via traditional documents such as PDF and Docx files
* Need a solution to minimize exposure to risk regarding transactions different contractors

# 4. List Assumptions
## Blockchain
Blockchain is a distributed ledger technology that maintains copies of an entire ledger across all nodes on its network. It has provided a trustless environment to conduct transactions that are reflected in this ledger. When we say “trustless”, we mean that mechanisms exist that all nodes on the network can agree on the canonical truth of the state of the ledger. Within these ledger transactions, we can add additional data. An example of this additional data could be a digital fingerprint of an external data source. Within the context of the specified problem, this fingerprint will be of a PDF document or documents.

### Key Terminology
* TxHash: stands for transaction hash (Also known as Transaction ID - TxID). It is the reference variable we use to store our checksum. This variable is stored in the mongoDB database.
* Private key: A key which only the owner knows. It is used sign on transactions as a way of demonstrating the owner of the wallet approving the transaction
* Public key: A key that is showed to the public. Everyone in the network can view this key.
* Client object: An instance of the Hedera SDK client and is used to do transactions.
* Testnet: A simulation of the real blockchain 

# 5. User Stories

As a user, I want to:
* Create and store digital fingerprints of PDF documents in a trustless manner
* View a record of my previously uploaded PDF fingerprints
* Compare PDF fingerprints to verify authenticity


# 6. User Interaction and Designs

https://www.figma.com/file/tP4O6yTorjTxj8trzy3wZn/Webpage?node-id=37%3A143


# 7. Questions

## Functionality
* What hashing function should be used to generate the fingerprint?
  * Perceptual, checksum, or cryptographic?
  * Different options have trade-offs between speed, reversibility, collision rate, and input-output similarity
* In the case of a fingerprint mismatch, does the user want a location of where the differences occur? If so, how to implement this functionality?

## Security
* Should documents be stored indefinitely on the server? What if the database was compromised?
* Can document hashing take place client-side so only the fingerprints are stored on the server?


# 8. Not Doing

* Storing PDF contents on the blockchain
  * Security: Documents can contain sensitive information which should not be exposed on a public blockchain (e.g., legal documents, contracts, non-disclosure agreements, medical records)
  * Technical limitations: Document file sizes are too large to efficiently store on the blockchain
* Handling file types other than PDF