# Short-Term vs Long-Term Memory in LLM Applications

## Key Idea

LLMs do not remember anything across requests.

All memory must be implemented by the **application architecture**.

Memory systems determine **what information enters the prompt**.

------------------------------------------------------------------------

# Short-Term Memory

## Definition

Short-term memory represents **information relevant to the current
session or conversation**.

Examples:

Recent chat messages\
Tool outputs\
Current task state\
Agent reasoning steps

## Example

User: Design a payment system\
Assistant: Architecture...\
User: Add Kafka for async processing\
User: Generate Terraform

The model must remember Kafka was added earlier.

This information lives in **short-term memory**.

## Storage

Typical storage systems:

Redis\
In-memory cache\
Session database\
Conversation store

Example structure:

session_id → list of messages

------------------------------------------------------------------------

# When Short-Term Memory Is Populated

Short-term memory is populated **after every interaction**.

Pipeline:

1.  User message received
2.  LLM response generated
3.  Both messages appended to session history

Example:

session_messages.append(user_message)\
session_messages.append(model_response)

This ensures the next prompt includes recent conversation.

------------------------------------------------------------------------

# Retrieval

Usually retrieved using a **sliding window**.

Example:

Retrieve last 6 messages.

Prompt:

System instructions\
Recent conversation\
User query

------------------------------------------------------------------------

# Long-Term Memory

## Definition

Long-term memory stores **persistent knowledge across sessions**.

Examples:

User preferences\
Technology stack\
Project details\
Enterprise knowledge

------------------------------------------------------------------------

# Example

Day 1:

User: My stack uses NestJS and Kafka.

Stored as long-term memory.

Day 10:

User: Design a scalable pipeline.

System retrieves memory:

User uses NestJS and Kafka.

Now the LLM generates a tailored architecture.

------------------------------------------------------------------------

# Storage Systems

Long-term memory often uses:

Vector databases

Qdrant\
Pinecone\
Weaviate

Relational databases

PostgreSQL\
MySQL

------------------------------------------------------------------------

# When Long-Term Memory Is Populated

Long-term memory is **not populated automatically for every message**.

Applications usually run a **memory extraction step**.

Example:

Conversation:

User: Our analytics pipeline uses ClickHouse.

A memory extraction model or rule extracts:

User uses ClickHouse for analytics.

This memory is stored in a vector DB or database.

------------------------------------------------------------------------

# Memory Extraction Pipeline

Conversation → Memory Extractor → Structured Fact → Memory Store

Example stored memory:

User uses ClickHouse for analytics.

Later retrieval happens when relevant queries appear.

------------------------------------------------------------------------

# Retrieval Pipeline

User Query → Embedding Model → Vector Search → Relevant Memories →
Prompt Builder → LLM

Example:

User asks:

How should I scale Kafka consumers?

Retrieved memories:

User uses NestJS microservices\
User uses Kafka

Prompt becomes:

System instructions\
User profile\
Recent conversation\
User query

------------------------------------------------------------------------

# Important Clarification

Memory retrieval is **not automatic**.

The application must:

1.  Retrieve memories
2.  Insert them into the prompt
3.  Call the LLM

------------------------------------------------------------------------

# Key Takeaway

Short-term memory manages **current conversation state**, while
long-term memory stores **persistent reusable knowledge** across
sessions.
