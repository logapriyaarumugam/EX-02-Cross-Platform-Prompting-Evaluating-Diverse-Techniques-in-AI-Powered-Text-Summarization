# EX-02 – Cross-Platform Prompting: Evaluating Diverse Techniques in AI-Powered Text Summarization

## AIM

To analyze how different prompting methods influence the quality of AI-generated text summaries and to compare the performance of various AI platforms such as ChatGPT, Gemini, Claude, and Microsoft Copilot.

## SCENARIO

An educational website wants to provide short and understandable summaries of technical articles for college students. The selected article is "The Basics of Blockchain Technology".

Different prompting methods are applied to generate summaries. The generated outputs are evaluated based on accuracy, clarity, readability, response time, and overall usefulness for students.

## OUTPUT

### Article: The Basics of Blockchain Technology

The given article explains blockchain as a decentralized digital ledger that stores information across multiple computers. It describes the structure of blocks, cryptographic hashing, consensus methods, decentralization, applications, and limitations of blockchain technology.

### 1. ZERO-SHOT PROMPT

**Prompt:**

Generate a short and informative summary of the article "The Basics of Blockchain Technology". Include its definition, working process, major features, applications, and limitations. Use simple English suitable for college students.

**MODEL OUTPUT:**

Blockchain is a digital record-keeping system that stores information across multiple computers without depending on a central authority. It contains connected blocks, and each block stores data, its own cryptographic hash, and the previous block's hash.

Cryptographic hashing helps protect the information by making unauthorized changes easy to identify. Blockchain networks use consensus methods such as Proof of Work and Proof of Stake to verify transactions.

Its major features include decentralization, transparency, and secure record management. Blockchain is used in banking, healthcare, supply chain management, and smart contracts.

However, it has some challenges, including slow transaction processing, high energy consumption in Proof of Work systems, implementation costs, and difficulty correcting recorded information.

### 2. FEW-SHOT PROMPT

**Prompt:**

I will provide an article and an example of a short summary. Follow the same writing style and prepare a summary of "The Basics of Blockchain Technology".

Example:

Input: Artificial Intelligence enables machines to perform tasks that normally require human intelligence.

Output: Artificial Intelligence is a technology that allows machines to perform intelligent tasks such as learning, reasoning, and problem-solving.

Now summarize the given blockchain article using a similar style.

**MODEL OUTPUT:**

Blockchain technology is a decentralized system used to store and manage digital information across a network of computers.

- **Block Structure:** Information is stored in blocks connected in chronological order.
- **Hashing:** Each block contains a unique cryptographic hash that helps identify changes in stored information.
- **Consensus:** Proof of Work and Proof of Stake are used to validate transactions.
- **Decentralization:** Data is maintained by multiple computers instead of a single authority.
- **Applications:** It is useful in banking, healthcare, supply chain tracking, and smart contracts.
- **Limitations:** Blockchain may have scalability problems, high operating costs, energy consumption, and difficulty correcting incorrect records.

Thus, blockchain provides a transparent and tamper-evident method of managing digital information.

### 3. ROLE-BASED PROMPT

**Prompt:**

Act as a blockchain technology trainer. Explain the article "The Basics of Blockchain Technology" to first-year computer science students. Prepare a simple summary with suitable headings and examples. Cover the working process, hashing, consensus mechanisms, applications, and challenges.

**MODEL OUTPUT:**

## Blockchain Technology – A Beginner's Overview

Blockchain is a modern technology used to store digital records in a distributed manner. Instead of keeping information in one central database, it shares the records among several computers called nodes.

**Working Process:**

1. Information is collected and stored in blocks.
2. Every block contains data and a unique cryptographic hash.
3. The hash of the previous block connects the blocks together.
4. New transactions are checked using consensus mechanisms.
5. Valid blocks are added to the existing blockchain.

**Important Concepts:**

- **Cryptographic Hash:** A digital fingerprint that helps identify changes in block data.
- **Proof of Work:** Miners solve complex mathematical problems to validate transactions.
- **Proof of Stake:** Validators are selected based on the cryptocurrency they stake.
- **Decentralization:** Multiple computers maintain copies of the ledger.

**Applications:**

Blockchain is used for tracking products, protecting medical records, supporting banking transactions, and executing smart contracts.

**Challenges:**

The technology may face slow transaction processing, electricity consumption, high implementation costs, and difficulties in modifying incorrect records.

Blockchain is an important technology for maintaining transparent and tamper-evident digital records.

### 4. CONTEXT-BASED PROMPT

**Prompt:**

You are creating learning material for undergraduate students who have limited knowledge of blockchain. They need a quick revision summary before their examination. Prepare an educational summary of the given article. Explain the basic concept, block structure, hashing, consensus methods, applications, and disadvantages in an easy-to-understand manner.

**MODEL OUTPUT:**

## Blockchain – Student Learning Summary

Blockchain is a distributed ledger system that records information across several computers. It provides transparency and reduces the need for a central authority.

**1. Block Structure**

A block contains three main elements:

- Data: Stores information such as transaction details.
- Hash: Represents the digital fingerprint of the block.
- Previous Hash: Connects the current block with the earlier block.

**2. Security and Verification**

Cryptographic hashing helps identify unauthorized changes. If the information in a block changes, its hash also changes. The connection between blocks makes modifications easier to detect.

**3. Consensus Methods**

- Proof of Work (PoW): Uses computational problems to validate transactions.
- Proof of Stake (PoS): Selects validators according to the cryptocurrency they stake.

**4. Uses of Blockchain**

- Banking: Helps support cross-border transactions.
- Healthcare: Helps manage medical records securely.
- Supply Chain: Tracks products from manufacturers to customers.
- Smart Contracts: Automatically perform predefined actions when conditions are satisfied.

**5. Disadvantages**

- Some networks have low transaction processing speeds.
- Proof of Work consumes considerable electricity.
- Implementation can be costly and complex.
- Incorrect information is difficult to correct after recording.

Blockchain is useful in many industries because it provides decentralized and transparent data management.

### 5. CONSTRAINT-BASED PROMPT

**Prompt:**

Prepare a summary of the blockchain article using the following conditions:

- Write between 100 and 130 words.
- Use simple English.
- Explain blockchain and its block structure.
- Include hashing and consensus mechanisms.
- Mention three applications.
- Include at least two limitations.
- Do not include unrelated information.
- Make the summary suitable for undergraduate students.

**MODEL OUTPUT:**

Blockchain is a decentralized digital ledger that stores information across multiple computers without a central authority. It organizes data into blocks connected through cryptographic hashes. Each block contains information, its own hash, and the previous block's hash. This structure helps identify unauthorized changes. Blockchain uses consensus mechanisms such as Proof of Work and Proof of Stake to verify transactions. It provides transparency and allows participants to maintain shared records. Its applications include supply chain tracking, healthcare record management, banking transactions, and smart contracts. However, blockchain has limitations such as slow transaction processing, high electricity consumption in Proof of Work networks, and expensive implementation. Correcting inaccurate information after it is recorded can also be difficult.

### 6. OUTPUT FORMAT-BASED PROMPT

**Prompt:**

Summarize the article "The Basics of Blockchain Technology" using the following headings:

1. Definition
2. Structure of Blockchain
3. Working Process
4. Major Features
5. Applications
6. Limitations
7. Conclusion

Use short paragraphs and bullet points. Maintain accuracy and use beginner-friendly English.

**MODEL OUTPUT:**

### 1. Definition

Blockchain is a distributed digital ledger that stores information securely across a network of computers without depending on a central authority.

### 2. Structure of Blockchain

Each block consists of:

- Data related to transactions.
- A cryptographic hash.
- The hash of the previous block.

### 3. Working Process

- New information is collected and grouped into blocks.
- Each block receives a cryptographic hash.
- Blocks are connected using previous block hashes.
- Consensus mechanisms validate transactions.
- Valid blocks are added to the blockchain.

### 4. Major Features

- **Decentralization:** Data is shared across multiple computers.
- **Transparency:** Participants can verify recorded transactions.
- **Security:** Hash connections help detect unauthorized modifications.
- **Consensus:** Network participants agree on valid transactions.

### 5. Applications

- **Banking:** Supports cross-border financial transactions.
- **Healthcare:** Helps maintain secure medical records.
- **Supply Chain:** Improves product tracking and transparency.
- **Smart Contracts:** Executes predefined actions automatically when conditions are met.

### 6. Limitations

- Slow transaction processing in some networks.
- High electricity consumption in PoW systems.
- Expensive implementation and maintenance.
- Difficulty correcting recorded errors.

### 7. Conclusion

Blockchain is a useful technology for decentralized data management. Although it has certain limitations, it provides important applications in finance, healthcare, and supply chain management.

## ALGORITHM

1. Start the experiment.
2. Select AI platforms such as ChatGPT, Gemini, Claude, and Microsoft Copilot.
3. Choose the article titled "The Basics of Blockchain Technology".
4. Enter the article into the selected AI platform.
5. Apply Zero-Shot Prompting to obtain a basic summary.
6. Apply Few-Shot Prompting by providing an example summary.
7. Apply Role-Based Prompting by assigning the role of a blockchain technology trainer.
8. Apply Context-Based Prompting by describing the educational needs of undergraduate students.
9. Apply Constraint-Based Prompting by specifying word limits and content requirements.
10. Apply Output Format-Based Prompting by providing suitable headings and bullet points.
11. Collect and save all generated summaries.
12. Evaluate the summaries based on accuracy, coherence, simplicity, speed, and user experience.
13. Compare the results obtained from different AI platforms.
14. Identify the prompting method that produces the most useful summary.
15. Record the observations and prepare the final conclusion.
16. Stop the experiment.

## RESULT

The experiment was carried out using six different prompting approaches to generate summaries of the article "The Basics of Blockchain Technology".

It was observed that different prompting techniques produced different styles and levels of detail. Zero-Shot Prompting generated a general summary, while Few-Shot Prompting followed the given example. Role-Based and Context-Based Prompting produced explanations suitable for the intended student audience. Constraint-Based and Output Format-Based Prompting helped maintain the required length and organization.

Therefore, clear and structured prompts can improve the usefulness, readability, and relevance of AI-generated text summaries. The overall performance of each AI platform can be determined by comparing its actual outputs and response times.
