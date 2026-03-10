# Conversation History Patterns in LLM Applications

## Why Conversation History Matters

LLMs only understand the **tokens provided in the prompt**. They do not
remember previous requests automatically.\
Applications must decide **how much of the conversation history to
send**.

Three common strategies are used:

1.  Full conversation history
2.  Sliding window
3.  Conversation summarization

------------------------------------------------------------------------

# 1. Full Conversation History

## Concept

Every LLM request contains the **entire conversation so far**.

Example:

User: Hello\
Assistant: Hi\
User: Explain Docker\
Assistant: ...\
User: How does it work with Kubernetes?

Prompt:

System instructions\
All previous messages\
Current user message

## Advantages

Simple implementation\
No information loss

## Problems

Context grows indefinitely\
Token cost increases\
Eventually exceeds context limits

## When To Use

Small chats\
Early prototypes\
Short-lived sessions

------------------------------------------------------------------------

# 2. Sliding Window

## Concept

Only the **last N messages** are sent to the model.

Example:

Conversation length: 50 messages\
Window size: 10

Only messages 41--50 are sent.

## Advantages

Predictable token size\
Lower cost\
Lower latency

## Problem

Important earlier information may be lost.

Example:

Message 3: My name is Aravind\
Message 60: What's my name?

The model cannot answer because message 3 is outside the window.

------------------------------------------------------------------------

# 3. Conversation Summarization

## Concept

Older conversation segments are summarized into a shorter
representation.

Example:

Original:

User explained a NestJS microservice architecture using Kafka and
ClickHouse.

Summary:

User is building a microservice system using NestJS, Kafka and
ClickHouse.

## Prompt Structure

System instructions\
Conversation summary\
Recent messages\
User question

## Advantages

Supports long conversations\
Reduces token usage\
Preserves important context

## Challenges

Summaries may lose detail\
Errors may accumulate over time

------------------------------------------------------------------------

# Best Practice

Most production systems combine:

Conversation Summary + Sliding Window

Example prompt:

System instructions\
Conversation summary\
Last 6 messages\
User question
