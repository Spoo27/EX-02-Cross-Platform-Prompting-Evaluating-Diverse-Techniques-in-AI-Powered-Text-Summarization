# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy
Coherence
Simplicity
Speed
User experience

## Input Article
### The Basics of Blockchain Technology
```
# The Basics of Blockchain Technology

Blockchain is a modern digital technology used to store and manage information securely across multiple computers. It is a distributed digital ledger that records transactions in a chronological order. Unlike traditional databases, blockchain does not depend on a single central authority. Instead, information is shared across a network of computers called nodes.

A blockchain consists of multiple blocks connected together using cryptographic techniques. Each block contains transaction data, a timestamp, and a cryptographic hash. The hash of the previous block connects it to the next block, creating a secure chain. If someone attempts to modify information in an existing block, its hash changes, making unauthorized modifications easy to detect.

Blockchain works through a decentralized network. When a user initiates a transaction, it is broadcast to the network. Network participants verify the transaction using a consensus mechanism. Once the transaction is validated, it is added to a new block and connected to the existing blockchain. The updated ledger is then distributed across the network.

There are different types of blockchain networks. Public blockchains allow anyone to participate, while private blockchains restrict access to authorized users. Consortium blockchains are managed by a group of organizations. Hybrid blockchains combine features of public and private networks.

One important feature of blockchain is decentralization, which reduces dependency on centralized authorities. Transparency allows participants to view recorded transactions. Cryptographic security protects information from unauthorized changes. Immutability ensures that recorded transactions cannot be easily altered. Smart contracts are self-executing programs stored on a blockchain that automatically perform actions when predefined conditions are satisfied.

Blockchain technology has several real-world applications. In banking and finance, it supports secure transactions and digital payments. In healthcare, it helps maintain secure medical records. In supply chain management, it improves product tracking and transparency. In education, it can verify academic certificates. It is also used in digital identity management, voting systems, and cryptocurrency platforms such as Bitcoin and Ethereum.

Despite its advantages, blockchain has certain limitations. Some networks consume large amounts of energy, especially those using Proof of Work. Transaction processing can be slow, and implementation costs can be high. Scalability, privacy, and regulatory challenges also affect its adoption.

In conclusion, blockchain is an innovative technology that provides decentralized, transparent, and secure data management. It has the potential to transform industries such as finance, healthcare, education, and supply chain management. Although challenges remain, continuous technological improvements are making blockchain more efficient and useful in modern applications.
```
## Prompts Used
## Prompt 1 – Basic Prompt
```
Summarize the given article titled "The Basics of Blockchain Technology" in simple English. Include the main concepts, working process, features, applications, advantages, and limitations.
```
## Prompt 2 – Role Prompt
```
Act as an experienced Blockchain Technology instructor. Explain and summarize the given article for undergraduate engineering students. Focus on the important technical concepts, blockchain architecture, working principles, and real-world applications. Use simple language and suitable examples.
```
## Prompt 3 – Context Prompt
```
You are part of a content curation team for an educational platform that provides quick summaries of technical research articles to undergraduate engineering students. Your task is to summarize the article "The Basics of Blockchain Technology". The summary should help students understand blockchain concepts, its architecture, working mechanism, types, features, applications, and challenges without reading the entire article.
```
## Prompt 4 – Constraint Prompt
```
Summarize the given article about Blockchain Technology by following these constraints:

1. Keep the summary between 150 and 200 words.
2. Use simple and understandable English.
3. Include all important technical concepts.
4. Avoid unnecessary explanations.
5. Do not add information that is not mentioned in the article.
6. Maintain factual accuracy and clarity.
7. Write for undergraduate engineering students.
```
## Prompt 5 – Output Format Prompt
```
Summarize the given article about Blockchain Technology using the following structured format:

1. Introduction:
2. Definition of Blockchain:
3. Working Process:
4. Types of Blockchain:
5. Key Features:
6. Real-World Applications:
7. Advantages:
8. Limitations:
9. Conclusion:

Use bullet points wherever appropriate and explain each section in simple English.
```
## Cross Platform AI Evaluation
## ChatGPT – Basic Prompt
```
Summarize the given article titled "The Basics of Blockchain Technology". Explain its definition, working process, types, features, advantages, limitations, and real-world applications in simple English.
```








## Result


