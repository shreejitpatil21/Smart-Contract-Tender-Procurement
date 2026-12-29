🏛️ Smart Contract Tender Procurement
Make Public Tenders Tamper-Evident with Blockchain-Backed Document Hashes

🔗 Repository: https://github.com/shreejitpatil21/Smart-Contract-Tender-Procurement
🌐 Live Demo: https://shreejitpatil21.github.io/Smart-Contract-Tender-Procurement/

🌟 The Vision

Public procurement depends on trust. Bidders need to know that a tender document was not changed after it was published, and that their bid was recorded as submitted. Ordinary databases can be edited by whoever controls them, which makes these promises hard to prove.

This project explores a simpler approach: store only a cryptographic fingerprint (SHA-256 hash) of each document on a blockchain. Anyone can recompute the hash of a file and check it against the recorded value. If even one character changes, the hash changes.

🎯 The Problem

Tender processes often run into these issues:

❌ A tender document is quietly edited after publication
❌ A bid is disputed because there is no reliable proof of when or what was submitted
❌ Verifying a document means trusting the organization that holds it
🛡️ The Solution

The project follows a simple, verifiable workflow:

📄 Tender document  →  🔐 SHA-256 hash  →  ⛓️ Recorded on-chain
📄 Bid document     →  🔐 SHA-256 hash  →  ⛓️ Recorded on-chain
📄 Any file         →  🔐 SHA-256 hash  →  ✅ Compared with the recorded hash

Publish a tender with its title, deadline, and document hash
Submit a bid by recording the bidder's document hash against that tender
Verify a bid by checking a file's hash against the one stored on-chain

🌐 Live Demo

Try the verification tool in your browser:

👉 https://shreejitpatil21.github.io/Smart-Contract-Tender-Procurement/

Select a file, and the page computes its SHA-256 fingerprint locally. Paste a recorded hash to check whether the file matches. The file is never uploaded anywhere.

📦 Project Files

File	Purpose
TenderRegistry.sol	Solidity smart contract for publishing tenders, submitting bid hashes, and awarding
index.html	Browser tool that computes a file's SHA-256 and checks it against a recorded hash
Remix test of the smart contract.png	Screenshot of contract testing in Remix
Verification page.png	Screenshot of the verification page

🧠 Smart Contract Functions

Function	What It Does
publishTender(title, deadline, docHash)	Registers a new tender and its document fingerprint
submitBid(id, bidHash)	Records a bid's document fingerprint for a given tender
verifyBid(id, index, fileHash)	Checks whether a file matches the recorded bid hash
Award function	Records the award decision for a tender

💻 Technology Stack

Layer	Technology
📜 Smart Contract	Solidity
🧪 Development & Testing	Remix IDE (Remix VM or a test network)
🌐 Verification Tool	HTML and JavaScript (SHA-256 computed in the browser)

🚀 How to Try It

Open the live demo or index.html in a browser, select a file, and copy its SHA-256 hash.
Open Remix and deploy TenderRegistry.sol on a test network such as Remix VM.
Call publishTender with a title, deadline, and the document hash.
Call submitBid with a tender ID and a bid hash.
Call verifyBid with the tender ID, bid index, and the file's hash to confirm the match.

⚠️ Current Status and Limitations

This is a learning version and a starting point, not a production system.

Not yet tested on a live network
No bid encryption, so bid hashes are visible on-chain
No login or user authentication
Hashes prove a file has not changed, but they do not prove who created it

🎯 Our Goal

Show how blockchain and cryptographic hashing can make procurement records easier to verify, and make the core idea understandable enough that every line of code can be explained and improved.

👨‍💻 Built By

Shreejit Patil (@shreejitpatil21)
