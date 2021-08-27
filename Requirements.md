Welcome to the Blockchain-Project wiki!

# User Stories

As a user, I want to:
* Create and store digital fingerprints of PDF documents in a trustless manner
* View a record of my previously uploaded PDF fingerprints
* Compare PDF fingerprints to verify authenticity


# User Interaction and Designs

https://www.figma.com/file/tP4O6yTorjTxj8trzy3wZn/Webpage?node-id=37%3A143


# Questions

Functionality
* What hashing function should be used to generate the fingerprint?
  * Perceptual, checksum, or cryptographic?
  * Different options have trade-offs between speed, reversibility, collision rate, and input-output similarity
* In the case of a fingerprint mismatch, does the user want a location of where the differences occur? If so, how to implement this functionality?

Security
* Should documents be stored indefinitely on the server? What if the database was compromised?
* Can document hashing take place client-side so only the fingerprints are stored on the server?


# Not Doing

* Storing PDF contents on the blockchain
  * Security: Documents can contain sensitive information which should not be exposed on a public blockchain (e.g., legal documents, contracts, non-disclosure agreements, medical records)
  * Technical limitations: Document file sizes are too large to efficiently store on the blockchain
* Handling file types other than PDF